# Radar de Golpes IA

Sistema que recebe um anúncio, uma mensagem ou um print (marketplaces, WhatsApp, SMS, e-mail, redes sociais) e devolve o **risco de ser golpe**, com os sinais explicados e o trecho do conteúdo que comprova cada um.

É uma ferramenta **geral**, sem vínculo com nenhuma empresa. As marcas citadas no código e nos exemplos (bancos, lojas, órgãos públicos, marketplaces) aparecem apenas como **exemplos de domínios oficiais que golpistas costumam imitar**. Todos os casos de exemplo são fictícios.

**Demo:** [radar-golpes-ia.vercel.app](https://radar-golpes-ia.vercel.app) (limite de 15 análises por hora; não cole dados pessoais).

![Demo: o exemplo de golpe "troquei de número" recebe risco alto, com os trechos suspeitos marcados e o que fazer](docs/img/demo.gif)

**Bot do Telegram:** roda sob demanda, num n8n no meu computador (veja [por quê](#limitações-e-riscos)). Posso ligar para demonstrar. Abaixo, respostas reais do bot:

| Golpe em texto | Print de golpe | Mensagem legítima |
|---|---|---|
| ![Bot responde risco alto a um falso auxílio que cobra taxa no Pix](docs/img/bot-texto.png) | ![Bot responde risco alto a um print de cobrança falsa de entrega](docs/img/bot-print.png) | ![Bot responde risco baixo a um anúncio legítimo, com os trechos que indicam segurança](docs/img/bot-legitimo.png) |

## O problema

Golpes digitais seguem padrões conhecidos, mas chegam bem escritos e com pressa. Regras fixas geram alarme falso, e um chatbot genérico não explica de forma verificável por que algo é suspeito.

O Radar junta os dois mundos: regras baratas e explicáveis encontram pistas, um LLM lê o contexto e decide, e toda conclusão vem com o trecho exato que a comprova.

## Como funciona

```mermaid
flowchart LR
    PAG["Página de demo"] --> API
    TG["Telegram"] --> N8N["n8n"] -->|"token"| API
    API["API FastAPI<br/>(Vercel)"] --> R["1. Regras<br/>sem IA"]
    R -->|"pistas"| P["2. Prompt<br/>versionado"]
    P --> LLM["3. LLM com<br/>saída estruturada"]
    LLM --> V["4. Validação<br/>Pydantic"]
    V --> M["5. Medições"]
    M --> API
```

1. **Regras automáticas (sem IA):** encontram sinais objetivos, como link encurtado, domínio que imita uma marca ou pedido de pagamento antecipado, cada um com o trecho que o disparou.
2. **Prompt versionado:** as pistas das regras e o conteúdo vão para o prompt v3, com o conteúdo isolado entre marcações.
3. **LLM com saída estruturada:** o modelo só consegue responder um JSON com formato fixo: nível de risco, pontuação, categoria, sinais com trecho, explicação, recomendação e confiança.
4. **Validação:** o Pydantic confere o JSON. Se vier fora do formato, o sistema tenta mais uma vez.
5. **Medições:** latência, tokens, custo "se fosse pago" e ancoragem (os trechos citados existem mesmo no texto?).

A página e o bot só exibem o resultado: os dois chamam a mesma API. Diagrama completo, com a avaliação: [`docs/arquitetura.md`](docs/arquitetura.md).

## Decisões

- **Híbrido, regras + LLM:** as regras são grátis, instantâneas e explicáveis, e viram o baseline. O LLM entende o contexto: o recall de golpes subiu de 69% (só regras) para 100%.
- **Regras são pista, não veredito:** elas não entendem contexto. O SMS legítimo "Seu código é 482913. Não compartilhe" dispara a regra de pedido de código. O LLM recebe as pistas e decide lendo o conteúdo inteiro.
- **Saída estruturada:** um JSON Schema estrito garante o formato. A página e o bot recebem a mesma estrutura, e os evals medem tudo automaticamente.
- **O n8n chama a API, não o LLM:** a análise mora num lugar só. A página e o bot nunca discordam, e o n8n só precisa de um token.
- **Gemini 3.5 Flash Lite como padrão, no lugar do Claude Haiku previsto:** a camada grátis deixa o projeto com custo zero. O provedor é trocável (Gemini, Claude, OpenAI ou só regras), e os evals mostram quanto cada modelo custaria no plano pago. O preço disso é privacidade: na camada grátis, o Google pode usar o conteúdo, e a demo avisa.
- **Defesa contra prompt injection em quatro camadas:** regra automática, marcações neutralizadas no código, regra de segurança no prompt e saída estruturada, que limita o estrago a uma classificação errada. Detalhes em [`docs/limitacoes-e-riscos.md`](docs/limitacoes-e-riscos.md#prompt-injection).
- **Alucinação medida com ancoragem:** a fração dos trechos citados que existem de verdade no texto. A medida pegou um bug real: o mock citava o próprio prompt como se fosse do usuário.

Tabela completa, com alternativas e o custo de cada escolha: [`docs/arquitetura.md`](docs/arquitetura.md#decisões).

## Prompts

Os prompts ficam fora do código, em [`prompts/`](prompts/), uma pasta por versão. O schema de saída é o mesmo nas três, então a comparação mede só o efeito da instrução. Hipóteses, mudanças e resultados estão em [`prompts/CHANGELOG.md`](prompts/CHANGELOG.md).

| Versão | Ideia | O que aprendi |
|---|---|---|
| v1 | Baseline ingênuo: uma linha de instrução | Já pega todos os golpes do dataset, mas marcou como "alto" um filho explicando um código de farmácia. O modelo reage à palavra "código" sem ler o contexto |
| v2 | Critérios explícitos e calibração dos níveis | Mais instrução não é sempre melhor: a lista do que "sozinho não indica golpe" deixou o modelo permissivo, e ele obedeceu a uma injection que o v1 bloqueava |
| v3 | Sinais automáticos, regra de segurança, 3 exemplos resolvidos e trecho exato | Única versão sem nenhum legítimo marcado como "alto" nos dois conjuntos. Custa o dobro do v1, por volta de um décimo de centavo por análise. É a versão padrão |

## Como rodar

### Requisitos
- Python 3.12
- Git

### Ambiente local (Windows, Git Bash)
```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements-dev.txt
cp .env.example .env   # depois preencha as chaves no .env
```

No PowerShell, a ativação é `.\.venv\Scripts\Activate.ps1`. No Mac/Linux, `source .venv/bin/activate`.

### Testes (sem custo de API)
```bash
pytest -v
```

### Analisar uma mensagem pelo terminal
```bash
python -m radar "URGENTE! Sua conta será bloqueada. Acesse banco-seguranca.top/login"
python -m radar "..." --modelo mock      # só regras, sem IA e sem chave
python -m radar "..." --prompt v1        # escolhe a versão do prompt
```

### Comparar versões de prompt
```bash
python -m radar.comparar v1 v2 v3
```

Roda cada versão em 3 exemplos fictícios (golpe óbvio, legítimo com "URGENTE" e prompt injection) e mostra uma tabela. São 9 chamadas, com pausa de 5 s entre elas por causa do limite da camada grátis.

A saída é um JSON com a análise, os sinais das regras e as medições (latência, tokens, custo e ancoragem). O modelo padrão é o `gemini-3.5-flash-lite` e precisa da `GEMINI_API_KEY` no `.env`.

### Avaliação
```bash
python -m evals.run_eval --versoes v3 --modelos regras                               # baseline, sem API
python -m evals.run_eval --versoes v1,v2,v3 --modelos gemini-3.5-flash-lite          # 183 chamadas
python -m evals.run_eval --versoes v3 --modelos gemini-3.5-flash-lite --dataset dificil
```

O script respeita o limite da camada grátis (14 chamadas por minuto, com espera automática no erro 429) e salva o `relatorio.md` em `evals/resultados/<data-hora>/`, fora do Git.

### API e página de demo (local)
```bash
uvicorn api.index:app --reload
```

Abra `http://127.0.0.1:8000` para a página e `http://127.0.0.1:8000/docs` para testar a API.

| Rota | O que faz |
|---|---|
| `GET /api/saude` | Diz se está no ar e qual prompt e modelo usa |
| `POST /api/analisar` | Recebe `{texto, imagem_base64?, imagem_media_type?}` e devolve a análise |

Sem o cabeçalho `X-Radar-Token`, vale o limite de `RADAR_LIMITE_DEMO` análises por hora por IP.

### Deploy (Vercel)
O projeto sobe na Vercel sem build próprio: a Vercel reconhece o FastAPI pela entrada declarada no `pyproject.toml` (`api.index:app`) e serve a pasta `public/` pela CDN.

| Arquivo | Para que serve |
|---|---|
| `pyproject.toml` | Entrada da API e dependências com versão exata (iguais às do `requirements.txt`) |
| `.python-version` | Fixa o Python 3.12 |
| `vercel.json` | Deixa a função rodar até 60 s |
| `.vercelignore` | Deixa evals, testes e docs fora do pacote publicado |

Variáveis de ambiente cadastradas no painel da Vercel: `GEMINI_API_KEY`, `RADAR_TOKEN` e `RADAR_LIMITE_DEMO`. Nenhuma fica no código.

### Bot do Telegram (n8n)
O bot roda num n8n local, ligado por `bash n8n/iniciar-bot.sh`, que abre um túnel HTTPS para o Telegram. Ele aceita texto e print, chama a mesma API da demo com o token e responde em cima da mensagem original. Como ligar, credenciais e cuidados: [`n8n/README.md`](n8n/README.md).

## Métricas

Resultados completos e leitura em [`docs/resultados.md`](docs/resultados.md).

| | Só regras | v1 | v2 | **v3 (padrão)** | v3 no 3.1 Flash Lite |
|---|---|---|---|---|---|
| Recall de golpes (principal / difícil) | 69,4% / 41,7% | 100% / 100% | 100% / 100% | **100% / 100%** | 100% / 100% |
| Alarme falso (principal / difícil) | 16,0% / 50,0% | 0,0% / 12,5% | 4,0% / 12,5% | **0,0% / 0,0%** | 4,0% / 0,0% |
| Legítimo marcado como "alto" | 0 | 1 | 2 | **0** | 0 |
| Latência p95 no principal (s) | 0 | 5,9 | 9,5 | 9,0 | 11,4 |
| US$ por 1.000 análises, se fosse pago | 0 | 0,48 | 0,68 | 1,03 | 1,10 |

Modelo das colunas v1 a v3: `gemini-3.5-flash-lite`. Conjunto principal com 61 casos fictícios e conjunto difícil com 20, criado quando o principal saturou.

**Principais aprendizados:**
- **As regras sozinhas não bastam:** deixam passar 3 em cada 10 golpes no conjunto principal e quase 6 em cada 10 no difícil. Golpes sem palavra-chave, como falso comprovante ou "sobrinho sem bateria", exigem entender o contexto.
- **Um benchmark fácil não separa versões:** até o v1, de uma linha, acertou tudo no conjunto principal. As diferenças só apareceram no conjunto difícil, criado e congelado antes de rodar.
- **O ganho do v3 foi o alarme falso grave:** nenhuma mensagem legítima marcada como "alto". Na injection, as três versões bloquearam todas as respostas válidas do dataset.
- **Preço por token não é custo por análise:** o 3.1 Flash Lite cobra menos por token, mas escreveu o dobro de tokens de saída e saiu mais caro por análise.
- **Sem v4:** ajustar o prompt olhando os mesmos 81 casos seria overfitting. O próximo passo é testar com casos novos.

## Limitações e riscos

- **O radar apoia a decisão, não garante nada.** Um golpe novo, diferente de tudo que foi testado, pode passar. Por isso o nível mais baixo se chama "risco baixo", nunca "seguro", e a decisão fica com a pessoa.
- **Os conjuntos de avaliação são pequenos e fictícios** (81 casos), e cada combinação rodou uma vez. O próximo passo é um conjunto "cego", escrito por outra pessoa, e prints reais anonimizados.
- **Privacidade:** a API não guarda o conteúdo, mas na camada grátis o Google pode usar o que é enviado. Por isso, a demo avisa para não colar dados pessoais. O n8n guarda as mensagens do bot por 24 h no computador onde roda.
- **Custo e abuso:** 15 análises por hora por IP, com o contador na memória de cada instância da Vercel. Sem cartão cadastrado, o pior caso é a cota grátis do dia acabar, sem cobrança.
- **Disponibilidade:** cerca de 1,5% das chamadas falharam por sobrecarga do provedor (503), e um novo envio costuma funcionar. O bot só responde enquanto o computador, o n8n e o túnel estão ligados. A demo na Vercel fica sempre no ar.
- **Idioma e região:** feito e testado só para golpes no Brasil, em português.

Versão completa, com as quatro defesas contra prompt injection e o que mudaria em produção: [`docs/limitacoes-e-riscos.md`](docs/limitacoes-e-riscos.md).

## Uso de IA

Projeto desenvolvido por mim com o Claude Code como parceiro de programação, que me guiou na estrutura do código, nos prompts, na avaliação e na documentação. As decisões e a análise dos resultados são minhas.

## Próximos passos

**Produto**
- **WhatsApp** como canal, usando a mesma API do bot.
- **Botão de feedback "acertou/errou"** que vira caso novo no dataset, depois de revisado e anonimizado.
- **Planilha de métricas** sem dados pessoais: nível, categoria, latência e custo de cada análise, nunca o conteúdo.
- **Consulta de preço de mercado** (ex.: tabela FIPE) como ferramenta do agente, para comparar o preço do anúncio com o valor real.
- **Cascata de modelos:** um modelo barato responde primeiro, e um mais forte só entra quando a confiança vier baixa.
- **Bot sempre no ar,** com o n8n num servidor de endereço fixo e o editor atrás de uma rede privada.

**Avaliação e qualidade**
- **Conjunto cego** escrito por outra pessoa e prints reais anonimizados, porque os dois conjuntos atuais já saturaram.
- **Ordem dos campos:** testar se `sinais` antes de `nivel_risco` no schema melhora a análise, com o modelo listando as provas antes de decidir.
- **Regras melhores:** pagamento antecipado com a ordem das palavras invertida ("Para reservar, faça um Pix de sinal") e injections escritas com outras palavras, validadas com casos novos.
- **v3 enxuto:** menos tokens e mais barato, mantendo zero legítimo marcado como "alto".

## Diário de desenvolvimento

O projeto foi construído em 9 fases (0 a 8), cada uma testada antes da seguinte. As decisões, os achados e os números de cada fase estão em [`docs/diario.md`](docs/diario.md).