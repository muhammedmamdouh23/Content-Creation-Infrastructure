# أوامر جاهزة — Audio

كل الأوامر مكتوبة عشان تتنفّذ زي ما هي بعد تغيير المسارات بس.

> **حالة التحقق:** أوامر التجميع وضبط المستوى (loudnorm) اتجربت فعليًا واشتغلت. أوامر Piper وDeepFilterNet وWhisper مكتوبة من واجهة كل أداة الرسمية، ومحتاجة تجربة أول مرة على جهاز فيه الأدوات مثبّتة قبل الاعتماد عليها في شغل حقيقي.

---

## 1. تحويل النص لكلام — Piper

**ملف واحد:**
```bash
piper -m voices/ar_JO-kareem-medium.onnx -f audio/parts/001.wav < audio/parts/001.txt
```

**كل الملفات مرة واحدة (تجميع):**
```bash
mkdir -p audio/parts
for f in audio/parts/*.txt; do
  piper -m voices/ar_JO-kareem-medium.onnx -f "${f%.txt}.wav" < "$f"
done
```

**ملاحظة:** النموذج الصوتي (`.onnx`) بيتنزّل مرة واحدة ويُستخدم بعد كده أوفلاين. اختار صوت واحد وثبّته لكل الحلقة.

---

## 2. تنظيف الصوت — DeepFilterNet

```bash
mkdir -p audio/clean
deepFilter audio/parts/001.wav -o audio/clean/
```

**دفعة واحدة:**
```bash
for f in audio/parts/*.wav; do
  deepFilter "$f" -o audio/clean/
done
```

---

## 3. تجميع مقاطع الصوت في ملف واحد — FFmpeg

```bash
printf "file '%s'\n" audio/clean/*.wav > audio/parts.txt
ffmpeg -f concat -safe 0 -i audio/parts.txt -c copy audio/voiceover.wav
```

**ملاحظة:** `-c copy` بيشتغل لما كل المقاطع بنفس التنسيق ونفس معدل العينات. لو الأداة اشتكت، استبدل `-c copy` بـ `-c:a pcm_s16le -ar 48000`.

---

## 4. ضبط مستوى الصوت — loudnorm

```bash
ffmpeg -i audio/voiceover.wav \
  -af loudnorm=I=-16:TP=-1.5:LRA=11 \
  -ar 48000 audio/voiceover-norm.wav
```

| الاستخدام | القيمة المقترحة لـ I |
|---|---|
| يوتيوب وفيديو | -16 |
| بودكاست | -16 |
| ريلز وتيك توك | -14 |

**تم التحقق:** الأمر ده اشتغل وطلع ملف WAV بمعدل 48000 ومستوى مضبوط.

---

## 5. تفريغ الكلام لمكتوب — Whisper

**الأدق (whisper):**
```bash
whisper audio/voiceover.wav \
  --model medium \
  --language ar \
  --task transcribe \
  --output_format srt \
  --output_dir subtitles/
```

**الأسرع (faster-whisper):**
```python
from faster_whisper import WhisperModel

model = WhisperModel("large-v3", device="cpu", compute_type="int8")
segments, info = model.transcribe("audio/voiceover.wav", language="ar", vad_filter=True)

def ts(t):
    h, m, s = int(t // 3600), int(t % 3600 // 60), t % 60
    return f"{h:02d}:{m:02d}:{s:06.3f}".replace(".", ",")

with open("subtitles/final.srt", "w", encoding="utf-8") as f:
    for i, seg in enumerate(segments, 1):
        f.write(f"{i}\n{ts(seg.start)} --> {ts(seg.end)}\n{seg.text.strip()}\n\n")
```

**الأخف (whisper.cpp):**
```bash
whisper-cli -m models/ggml-medium.bin -l ar -osrt -f audio/voiceover.wav
```

---

## 6. صوت إلكتروني سريع للاختبار — eSpeak NG

```bash
espeak-ng -v ar -s 150 -f audio/parts/001.txt -w audio/test.wav
```

---

## 7. تحقق سريع

**مدة كل ملف صوت:**
```bash
for f in audio/clean/*.wav; do
  echo -n "$f  "; ffprobe -v error -show_entries format=duration -of csv=p=0 "$f"
done
```

**المدة الكلية:**
```bash
ffprobe -v error -show_entries format=duration -of csv=p=0 audio/voiceover.wav
```
