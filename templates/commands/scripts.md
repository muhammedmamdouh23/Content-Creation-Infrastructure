# أوامر جاهزة — Scripts

كل الأوامر دي بتشتغل محليًا، من غير إنترنت ومن غير أي مفتاح API.

---

## Ollama

**تنزيل نموذج وتشغيله:**
```bash
ollama pull qwen2.5:7b
ollama run qwen2.5:7b
```

**تشغيل برومبت من ملف وحفظ الناتج:**
```bash
ollama run qwen2.5:7b < templates/prompts/idea-prompts.md > ideas.md
```

**نداء عبر الواجهة البرمجية المحلية (مناسب للسكربتات):**
```bash
curl -s http://localhost:11434/api/generate -d '{
  "model": "qwen2.5:7b",
  "prompt": "اكتب 10 زوايا لفيديو عن تنسيق الحدائق المنزلية",
  "stream": false
}' | python3 -c "import sys,json; print(json.load(sys.stdin)['response'])" > ideas.md
```

**قاعدة:** برومبت واحد مجمّع أوفر من عشر نداءات صغيرة.

---

## llama.cpp

**تشغيل نموذج GGUF مباشرة:**
```bash
llama-cli -m models/qwen2.5-7b-instruct-q4_k_m.gguf \
  -p "اكتب هيكل فيديو 60 ثانية عن توفير الكهرباء في البيت" \
  -n 512 --temp 0.7 --ctx-size 4096
```

**وضع الخادم (لو هتستخدمه من سكربت):**
```bash
llama-server -m models/qwen2.5-7b-instruct-q4_k_m.gguf --port 8080 -c 4096
```

---

## Transformers (مهمة واحدة محددة)

```python
from transformers import pipeline

summarizer = pipeline("summarization", model="facebook/bart-large-cnn")
print(summarizer(open("research.txt", encoding="utf-8").read()[:3000], max_length=180))
```

---

## LangChain (سلسلة ثابتة: فكرة ← هيكل ← سكريبت)

```python
from langchain_ollama import ChatOllama
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOllama(model="qwen2.5:7b", temperature=0.7)

prompt = ChatPromptTemplate.from_template(
    "الموضوع: {topic}\nالجمهور: {audience}\nاكتب هيكل فيديو {seconds} ثانية في 5 مشاهد."
)
chain = prompt | llm
print(chain.invoke({"topic": "تنسيق الحدائق", "audience": "أصحاب بيوت", "seconds": 60}).content)
```

---

## اختيار النموذج

| الحاجة | النموذج المقترح | ملاحظة |
|---|---|---|
| أفكار سريعة | نموذج 7B | كفاية وسريع |
| تحليل عميق | نموذج 14B أو أكبر | أبطأ، يحتاج ذاكرة أكتر |
| تلخيص نصوص طويلة | نموذج بسياق كبير | راجع حجم السياق قبل الاختيار |
| تشغيل على جهاز ضعيف | نموذج 3B مع llama.cpp | أبطأ في الجودة، أخف في الذاكرة |

**قاعدة الاقتصاد:** كل مخرج يتحفظ في ملف فور توليده، عشان متولّدش تاني.
