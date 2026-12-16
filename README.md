<p><img src="assets/topo.svg" width="100%" alt="Idelcio Forest. Backend com Laravel e Python. IA integrada em sistemas reais. Diagrama: Laravel, fila, Python e IA, com resposta em JSON."></p>

<p><a href="README.md"><img src="assets/lang-pt-on.svg" width="49%" alt="Português"></a> <a href="README.en.md"><img src="assets/lang-en.svg" width="49%" alt="English"></a></p>

Sou desenvolvedor full-stack com foco em backend. Construo aplicações em Laravel, microsserviços em Python e a integração com modelos de IA que faz os dois trabalharem juntos: extração de dados de PDF, transcrição de áudio, geração de imagem e vídeo.

<a href="https://auroraprompts.com"><img src="assets/btn-site.svg" height="40" alt="auroraprompts.com"></a>
<a href="https://www.linkedin.com/in/idelcio-da-silva-forest-879179166"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>
<a href="mailto:idelcioforest@gmail.com"><img src="assets/btn-email.svg" height="40" alt="E-mail"></a>

## Stack

| Área | O que uso |
| --- | --- |
| **IA** | OpenAI, Google Gemini, Fal.ai, engenharia de prompt, speech-to-text, extração de dados de documentos |
| **Python** | Flask, PyMuPDF, microsserviços |
| **Laravel** | PHP, Blade, Alpine.js, Tailwind, filas, webhooks, APIs REST |
| **Dados** | MySQL, SQL |
| **Pagamentos** | Pagar.me, Stripe, assinaturas, comissões, reembolsos |
| **Também** | Node.js, JavaScript |
| **Estudando** | FastAPI, TypeScript, Vue 3, React, PostgreSQL, Docker, Spring Boot |

## Projetos

### Metron: dados de PDF com IA

<p><img src="assets/metron.svg" width="100%" alt="Laravel envia o PDF ao microsserviço; Python extrai o conteúdo com PyMuPDF; a IA estrutura os dados com GPT e Gemini; Python normaliza, calcula e gera gráficos."></p>

Microsserviço em Flask que transforma PDFs técnicos em dados estruturados. Funciona integrado ao Gocal, a aplicação principal em Laravel.

`Python` `Flask` `PyMuPDF` `OpenAI` `Gemini` `Laravel`

### FSM: de áudio para relatório

<p><img src="assets/fsm.svg" width="100%" alt="Laravel recebe o áudio ou o texto; a IA transcreve a fala e reescreve como relatório; MySQL salva na ordem de serviço."></p>

Plataforma de ordens de serviço. O técnico fala ou digita o que fez em campo, e a IA devolve um relatório organizado.

`Laravel` `MySQL` `Speech-to-text` `OpenAI`

### AuroraPrompts: geração de conteúdo com IA

<p><img src="assets/auroraprompts.svg" width="100%" alt="Laravel confere assinatura e créditos; a IA monta o prompt com GPT e gera imagem ou vídeo; MySQL registra o uso de créditos."></p>

Meu produto próprio. Gera prompts, imagens e vídeos, com cobrança por créditos, assinaturas, cupons e comissões de afiliados e revendedores.

`Laravel` `MySQL` `OpenAI` `Fal.ai` `Pagar.me` `Stripe`

### Outros

| Projeto | O que faz | Stack |
| --- | --- | --- |
| [Studio 85](https://github.com/idelcioforest-cyber/studio85) | Gestão de lava-rápido com WhatsApp | NestJS, React, MySQL |
| Agendeoo | Agendamento integrado ao WhatsApp | Laravel |
| Pet Dudis | Loja, agenda e clube de assinatura | Laravel, MySQL |
| Stilo Workspace | Notas, documentos e projetos em equipe | Node.js, MySQL |
| TagPDF | Marcação e busca de conteúdo em PDFs | PHP |

## Como eu ligo Laravel e Python

Exemplo simplificado: o Laravel coloca o arquivo na fila, e o Python devolve os dados já estruturados.

```php
class ExtrairDocumento implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;

    public function __construct(public Documento $documento) {}

    public function handle(): void
    {
        $dados = Http::timeout(120)
            ->attach('pdf', Storage::get($this->documento->caminho), 'documento.pdf')
            ->post(config('services.extrator.url').'/extrair')
            ->throw()
            ->json();

        $this->documento->update(['dados' => $dados, 'status' => 'pronto']);
    }
}
```

```python
@app.post("/extrair")
def extrair():
    pdf = request.files["pdf"].read()

    with pymupdf.open(stream=pdf, filetype="pdf") as doc:
        texto = "\n".join(pagina.get_text() for pagina in doc)

    resposta = client.chat.completions.create(
        model=os.environ["OPENAI_MODEL"],
        response_format={"type": "json_object"},
        messages=[
            {"role": "system", "content": "Extraia os campos do documento e responda em JSON."},
            {"role": "user", "content": texto},
        ],
    )
    return jsonify(json.loads(resposta.choices[0].message.content))
```

A maior parte do meu código está em repositórios privados. Quer ver algum projeto funcionando? Me chama no LinkedIn.
