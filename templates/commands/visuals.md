# أوامر جاهزة — Visuals

> **حالة التحقق:** سكربت القص والتوحيد بـ Pillow (قسم 3) اتجرب فعليًا وطلع صور 1080×1920 سليمة. أوامر rembg وbackgroundremover وOpenCV مكتوبة من واجهة كل أداة الرسمية ومحتاجة تجربة أول مرة على جهاز فيه الأدوات مثبّتة.

---

## 1. إزالة الخلفية — rembg

**صورة واحدة:**
```bash
rembg i images/001.png images/001-nobg.png
```

**مجلد كامل:**
```bash
rembg p images/ images/nobg/
```

**ملاحظة:** المخرج PNG بخلفية شفافة. لو محتاج خلفية بلون معين، ضيفها بعد كده بـ Pillow.

---

## 2. إزالة الخلفية من صورة — backgroundremover

```bash
backgroundremover -i images/001.jpg -o images/001-nobg.png
```

**ملاحظة:** نفس الأداة بتشتغل على الفيديو كمان. راجع الـ README بتاعها للأعلام الخاصة بالفيديو قبل ما تستخدمها، عشان الخيارات بتتغير بين الإصدارات.

---

## 3. توحيد المقاس والقص — Pillow

**قص مركزي لمقاس موحد:**
```python
from PIL import Image
import glob, os

TARGET = (1920, 1080)  # أو (1080, 1920) للرأسي

for path in sorted(glob.glob("images/*.png")):
    im = Image.open(path).convert("RGB")
    tw, th = TARGET
    scale = max(tw / im.width, th / im.height)
    im = im.resize((round(im.width * scale), round(im.height * scale)), Image.LANCZOS)
    left = (im.width - tw) // 2
    top = (im.height - th) // 2
    im.crop((left, top, left + tw, top + th)).save(path, quality=95)
    print("ok", path, TARGET)
```

**إضافة خلفية بلون بعد العزل:**
```python
from PIL import Image

fg = Image.open("images/001-nobg.png").convert("RGBA")
bg = Image.new("RGBA", fg.size, (18, 18, 22, 255))
Image.alpha_composite(bg, fg).convert("RGB").save("images/001-final.png")
```

---

## 4. فحص سريع لكل الصور

**المقاسات:**
```python
from PIL import Image
import glob

for p in sorted(glob.glob("images/*.png")):
    print(p, Image.open(p).size)
```

**التحقق إن كل الصور بنفس المقاس:**
```python
from PIL import Image
import glob, collections

sizes = collections.Counter(Image.open(p).size for p in glob.glob("images/*.png"))
print(sizes)
print("موحّد" if len(sizes) == 1 else "في اختلاف في المقاسات")
```

---

## 5. معالجة متقدمة — OpenCV

**كشف الوجوه لتحديد أفضل قص:**
```python
import cv2

img = cv2.imread("images/001.png")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
faces = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")
print("وجوه:", faces.detectMultiScale(gray, 1.1, 5))
```

**تحسين الإضاءة (توازن تلقائي):**
```python
import cv2

img = cv2.imread("images/001.png")
lab = cv2.cvtColor(img, cv2.COLOR_BGR2LAB)
l, a, b = cv2.split(lab)
l = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8)).apply(l)
cv2.imwrite("images/001-bright.png", cv2.cvtColor(cv2.merge((l, a, b)), cv2.COLOR_LAB2BGR))
```

---

## 6. تسمية متسلسلة

```bash
cd images && i=1; for f in $(ls -1 *.png | sort); do
  mv "$f" "$(printf '%03d' $i).png"; i=$((i+1));
done
```

**قاعدة:** ثلاث أرقام (001، 002، …) عشان الترتيب يفضل صح بعد 99.

---

## 7. توليد الصور — Diffusers

```python
from diffusers import AutoPipelineForText2Image
import torch

pipe = AutoPipelineForText2Image.from_pretrained(
    "stabilityai/sd-turbo", torch_dtype=torch.float16, variant="fp16"
).to("cuda")

prompt = ("شاب بيقف قدام شباك في الصبح، ضوء دافي من الشمال، كادر متوسط، "
          "تصوير سينمائي، عمق ميدان ضحل، بدون نص")
image = pipe(prompt=prompt, num_inference_steps=4, guidance_scale=0.0).images[0]
image.save("images/001.png")
```

**لدفعة مشاهد:** كرر النداء في حلقة، مع نفس وصفة النمط وseed ثابت، واحفظ كل صورة باسم مرقّم.

**ComfyUI:** شغّل الواجهة، ابنِ graph مرة واحدة، واحفظه كـ workflow JSON. بعد كده أي مشهد جديد بيتولّد بنفس الإعدادات من غير ما تعيد البناء.
