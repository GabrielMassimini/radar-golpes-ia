# Arquitetura

## Fluxo

```mermaid
flowchart TD
    PAG["Página de demo<br/>public/index.html"] -->|"texto ou print"| API
    TG["Telegram"] -->|"webhook HTTPS<br/>(túnel cloudflared)"| N8N["n8n local<br/>n8n/radar-telegram-bot.json"]
    N8N -->|"POST + X-Radar-Token"| API

    API["API FastAPI na Vercel<br/>api/index.py<br/>valida entrada, limite por IP,<br/>não grava conteúdo"] --> DET["Detector<br/>radar/detector.py"]

    DET --> R["1. Regras sem IA<br/>radar/sinais.py"]
    R -->|"pistas com trecho"| P["2. Prompt versionado<br/>prompts/v3"]
    P --> LLM["3. LLM com saída estruturada<br/>gemini-3.5-flash-lite"]
    LLM --> V["4. Validação Pydantic<br/>radar/schema.py<br/>+1 tentativa se vier fora do formato"]
    V --> M["5. Medições<br/>latência, tokens, custo, ancoragem"]
    M -->|"análise + pistas + medições"| API

    subgraph AVAL["Fora do caminho do usuário"]
        DS["evals/dataset.jsonl<br/>evals/dataset_dificil.jsonl"] --> EV["evals/run_eval.py"]
        EV --> RES["docs/resultados.md"]
    end
    EV -.->|"chama o mesmo detector"| DET
```

1. **Regras** ([`radar/sinais.py`](../radar/sinais.py)): 14 sinais objetivos (links, pagamento antecipado, pedido de código, tentativa de manipular a IA e outros). Cada sinal traz o trecho exato do texto. Não custam nada e respondem na hora.
2. **Prompt** ([`prompts/`](../prompts/)): a versão padrão, v3, recebe as pistas das regras e o conteúdo entre marcações `<conteudo_analisado>`.
3. **LLM:** responde preenchendo um JSON Schema estrito. O provedor é trocável: Gemini (padrão), Claude, OpenAI ou só regras.
4. **Validação:** o Pydantic confere a resposta. Se vier fora do formato, o detector tenta mais uma vez.
5. **Medições:** toda análise devolve latência, tokens, custo "se fosse pago" e ancoragem (fração dos trechos citados que existem de verdade no texto).

A página e o bot só mostram o resultado. Nenhum dos dois fala com o LLM.

## Decisões

| Decisão | Alternativa descartada | Por quê | O que custa |
|---|---|---|---|
| Regras + LLM | Só regras ou só LLM | As regras são grátis, explicáveis e servem de baseline. O LLM entende o contexto: o recall subiu de 69% para 100% no conjunto principal | Duas peças para manter |
| Regras como pista, não veredito | As regras decidem | Elas não entendem contexto. O SMS legítimo "Seu código é 482913. Não compartilhe" dispara a regra de pedido de código | O LLM pode ignorar uma pista certa |
| Saída estruturada com JSON Schema estrito | Texto livre interpretado depois | O formato é garantido, a página e o bot recebem a mesma estrutura e os evals medem tudo automaticamente | O Claude não aceita `minimum`/`maximum` no schema, então o Pydantic confere a faixa 0–100 |
| Prompts em arquivos, com versão | Prompt escrito no código | Comparar versões com o mesmo dataset e registrar hipótese e resultado de cada uma | Mais arquivos para manter |
| Gemini 3.5 Flash Lite na camada grátis (a especificação previa Claude Haiku) | Claude Haiku, pago | O projeto roda sem custo. O código trata o provedor como peça trocável, e os evals mostram quanto cada modelo custaria no plano pago | Na camada grátis, o Google pode usar o conteúdo. Cerca de 1,5% das chamadas falharam por sobrecarga (503) |
| v3 como padrão | v1, que custa metade | Única versão sem nenhum legítimo marcado como "alto" nos dois conjuntos | Prompt maior: US$ 1,03 contra US$ 0,48 por mil análises, se fosse pago |
| O n8n chama a API, não o LLM | Montar a análise dentro do n8n | A análise mora num lugar só, e a página e o bot dão sempre o mesmo resultado. O n8n só precisa de um token | O bot depende da API estar no ar |
| API sem CORS | CORS liberado | A página é servida pela própria API, e o n8n chama de servidor para servidor. Com CORS, qualquer site usaria a cota pelo navegador dos visitantes | Nenhum |
| Limite de 15 análises por hora por IP, em memória | Contador num banco (Redis/KV) | Nada de infraestrutura extra. A proteção de verdade é não ter cartão cadastrado: o pior caso é a cota do dia acabar | Cada instância da Vercel tem o próprio contador |
| Vercel Hobby | Servidor próprio | Grátis, com HTTPS e deploy a cada push | A função roda por até 60 s, então os tempos limite do SDK foram reduzidos |
| n8n no computador com túnel rápido | n8n num servidor | Custo zero e nenhuma máquina ligada sem uso | O bot só responde com o computador ligado |
| Medir ancoragem | Confiar nos trechos citados | Detecta trecho inventado pelo modelo. Pegou um bug real: o mock citava o próprio prompt | Só confere trecho literal de texto. Em print não há texto para comparar |