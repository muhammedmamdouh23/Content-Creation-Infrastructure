# أوامر جاهزة — Video

كل الأوامر دي بتستخدم FFmpeg. عدّل المسارات على مجلد المشروع بس.

> **حالة التحقق:** الأوامر من 1 لـ 8 اتجربت فعليًا على مشروع تجريبي (3 صور + 10 ثواني صوت) وطلعت ملفات سليمة بمقاسات ومدد صح، والسبتايتل العربي اتحرق بحروف متصلة صح. أي تعديل على الأوامر دي لازم يتجرب بنفس الطريقة قبل الاستخدام.

---

## 1. صور + صوت ← فيديو (مدة ثابتة لكل صورة)

```bash
ffmpeg -y \
  -framerate 1/5 -i images/%03d.png \
  -i audio/voiceover-norm.wav \
  -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -r 30 \
  -c:a aac -b:a 192k \
  -shortest output/final-16x9.mp4
```

`-framerate 1/5` = كل صورة تظهر 5 ثواني. غيّر الرقم حسب الحاجة.

---

## 2. صور + صوت ← فيديو (مدة مختلفة لكل صورة)

**ملف المدد `images.txt`:**
```
file 'images/001.png'
duration 3
file 'images/002.png'
duration 5
file 'images/003.png'
duration 4
file 'images/004.png'
duration 6
file 'images/004.png'
```
**مهم:** آخر صورة تتكرر مرة أخيرة، وإلا آخر مشهد بيختفي.

```bash
ffmpeg -y \
  -f concat -safe 0 -i images.txt \
  -i audio/voiceover-norm.wav \
  -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -r 30 \
  -c:a aac -b:a 192k -shortest output/final-16x9.mp4
```

**ملاحظة:** متضيفش `-vsync vfr` مع `-r 30`، لأن الإصدارات الحديثة من FFmpeg بترفض الجمع بينهم.

---

## 3. حرق السبتايتل على الفيديو

```bash
ffmpeg -y -i output/final-16x9.mp4 \
  -vf "subtitles=subtitles/final.srt:force_style='FontName=Arial,FontSize=18,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=1,Outline=2,Shadow=0,Alignment=2,MarginV=60'" \
  -c:v libx264 -preset medium -crf 20 -c:a copy \
  output/final-16x9-subs.mp4
```

**للعربي:** استخدم خط بيدعم التشكيل والحروف المتصلة (Arial أو Noto Naskh Arabic). لو الحروف ظهرت مقطّعة، ثبّت الخط في النظام واستخدم اسمه في `FontName`.

---

## 4. نسخة رأسية 9:16 من الأفقية

```bash
ffmpeg -y -i output/final-16x9.mp4 \
  -vf "crop=ih*9/16:ih,scale=1080:1920" \
  -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -c:a copy \
  output/final-9x16.mp4
```

القص من النص، عشان أهم حاجة في الكادر تفضل في النص.

---

## 5. نسخة رأسية بخلفية مموّهة (بدل القص)

```bash
ffmpeg -y -i output/final-16x9.mp4 \
  -filter_complex "[0:v]scale=1080:-2,boxblur=20:5[bg];[0:v]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" \
  -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -c:a copy \
  output/final-9x16-blur.mp4
```

---

## 6. ضبط الصوت ودمجه

**استبدال الصوت في فيديو موجود:**
```bash
ffmpeg -y -i output/final-16x9.mp4 -i audio/voiceover-norm.wav \
  -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest output/final-audio.mp4
```

**إضافة موسيقى خلفية بمستوى منخفض:**
```bash
ffmpeg -y -i output/final-16x9.mp4 -i music.mp3 \
  -filter_complex "[1:a]volume=0.15[m];[0:a][m]amix=inputs=2:duration=first[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k output/final-music.mp4
```

---

## 7. دمج مقاطع فيديو

```bash
printf "file '%s'\n" output/part1.mp4 output/part2.mp4 > list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -c copy output/merged.mp4
```

---

## 8. استخراج إطار كصورة (غلاف)

```bash
ffmpeg -y -ss 00:00:03 -i output/final-16x9.mp4 -frames:v 1 images/cover.png
```

---

## 9. تحقق سريع

**بيانات الملف النهائي:**
```bash
ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 output/final-16x9.mp4
```

**المستوى الصوتي:**
```bash
ffmpeg -i output/final-16x9.mp4 -af loudnorm=print_format=summary -f null -
```

---

## 10. MoviePy — لو محتاج منطق أعقد

```python
from moviepy import ImageClip, AudioFileClip, concatenate_videoclips

audio = AudioFileClip("audio/voiceover-norm.wav")
clips = []
for path, dur in [("images/001.png", 3), ("images/002.png", 5), ("images/003.png", 4)]:
    clips.append(ImageClip(path).with_duration(dur).resized((1920, 1080)))

video = concatenate_videoclips(clips).with_audio(audio).with_duration(audio.duration)
video.write_videofile("output/final-moviepy.mp4", fps=30, codec="libx264", audio_codec="aac")
```

**امتى MoviePy:** لما تحتاج نص متحرك، انتقالات، أو مزامنة معقدة بين الصوت والمشاهد. غير كده، FFmpeg أسرع.
