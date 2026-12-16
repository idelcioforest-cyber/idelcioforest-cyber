<p><img src="assets/topo-en.svg" width="100%" alt="Idelcio Forest. Backend with Laravel and Python. AI built into real systems. Diagram: Laravel, queue, Python and AI, with a JSON response."></p>

<p><a href="README.md"><img src="assets/lang-pt.svg" width="49%" alt="Português"></a> <a href="README.en.md"><img src="assets/lang-en-on.svg" width="49%" alt="English"></a></p>

I'm a full-stack developer focused on backend. I build Laravel applications, Python microservices and the AI model integration that makes them work together: data extraction from PDFs, audio transcription, image and video generation.

<a href="https://auroraprompts.com"><img src="assets/btn-site.svg" height="40" alt="auroraprompts.com"></a>
<a href="https://www.linkedin.com/in/idelcio-da-silva-forest-879179166"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>
<a href="mailto:idelcioforest@gmail.com"><img src="assets/btn-email.svg" height="40" alt="E-mail"></a>

## Stack

| Area | What I use |
| --- | --- |
| **AI** | OpenAI, Google Gemini, Fal.ai, prompt engineering, speech-to-text, document data extraction |
| **Python** | Flask, PyMuPDF, microservices |
| **Laravel** | PHP, Blade, Alpine.js, Tailwind, queues, webhooks, REST APIs |
| **Data** | MySQL, SQL |
| **Payments** | Pagar.me, Stripe, subscriptions, commissions, refunds |
| **Also** | Node.js, JavaScript |
| **Learning** | FastAPI, TypeScript, Vue 3, React, PostgreSQL, Docker, Spring Boot |

## Projects

### Metron: PDF data with AI

<p><img src="assets/metron-en.svg" width="100%" alt="Laravel sends the PDF to the microservice; Python extracts content with PyMuPDF; AI structures the data with GPT and Gemini; Python normalizes, computes and builds charts."></p>

A Flask microservice that turns technical PDFs into structured data. It works with Gocal, the main Laravel application.

`Python` `Flask` `PyMuPDF` `OpenAI` `Gemini` `Laravel`

### FSM: from audio to report

<p><img src="assets/fsm-en.svg" width="100%" alt="Laravel receives audio or text; AI transcribes the speech and rewrites it as a report; MySQL saves it to the work order."></p>

A work order platform. Technicians say or type what they did in the field, and AI returns an organized report.

`Laravel` `MySQL` `Speech-to-text` `OpenAI`

### AuroraPrompts: AI content generation

<p><img src="assets/auroraprompts-en.svg" width="100%" alt="Laravel checks plan and credits; AI builds the prompt with GPT and generates an image or video; MySQL logs credit usage."></p>

My own product. It generates prompts, images and videos, with credit billing, subscriptions, coupons, and affiliate and reseller commissions.

`Laravel` `MySQL` `OpenAI` `Fal.ai` `Pagar.me` `Stripe`

### Others

| Project | What it does | Stack |
| --- | --- | --- |
| [Studio 85](https://github.com/idelcioforest-cyber/studio85) | Car wash management with WhatsApp | NestJS, React, MySQL |
| Agendeoo | Scheduling integrated with WhatsApp | Laravel |
| Pet Dudis | Store, bookings and subscription club | Laravel, MySQL |
| Stilo Workspace | Notes, documents and projects for teams | Node.js, MySQL |
| TagPDF | Tagging and finding content in PDFs | PHP |

## How I connect Laravel and Python

Simplified example: Laravel queues the file, and Python returns structured data.

```php
class ExtractDocument implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;

    public function __construct(public Document $document) {}

    public function handle(): void
    {
        $data = Http::timeout(120)
            ->attach('pdf', Storage::get($this->document->path), 'document.pdf')
            ->post(config('services.extractor.url').'/extract')
            ->throw()
            ->json();

        $this->document->update(['data' => $data, 'status' => 'ready']);
    }
}
```

```python
@app.post("/extract")
def extract():
    pdf = request.files["pdf"].read()

    with pymupdf.open(stream=pdf, filetype="pdf") as doc:
        text = "\n".join(page.get_text() for page in doc)

    response = client.chat.completions.create(
        model=os.environ["OPENAI_MODEL"],
        response_format={"type": "json_object"},
        messages=[
            {"role": "system", "content": "Extract the document fields and reply in JSON."},
            {"role": "user", "content": text},
        ],
    )
    return jsonify(json.loads(response.choices[0].message.content))
```

Most of my code lives in private repositories. Want to see a project running? Message me on LinkedIn.
