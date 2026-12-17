# ConnectSat · ARIA

Quando um satélite de internet rural degrada, o engenheiro de plantão vê números (latência, throughput, temperatura) e precisa traduzir isso rápido em gravidade e impacto. Esta CLI simula a telemetria de um satélite LEO e usa um LLM com few-shot prompting para explicar cada anomalia: diagnóstico, severidade, impacto em escolas e postos de saúde atendidos e recomendação.

![Banner e interface inicial](assets/screenshot_banner.png)
![ARIA analisando uma anomalia crítica](assets/screenshot_analise.png)

Vídeo de demonstração: https://www.youtube.com/watch?v=9tbE1OJr1ho

**Meu papel:** fiz em dupla com Thor Ferreira Camargo (FIAP, Global Solution 2026.1, Prompt Engineering and AI); os commits do repositório são meus.

## Stack e como rodar

Python 3.10+, cliente `ollama` apontando para o **Ollama Cloud** (`gpt-oss:120b`), Rich e prompt-toolkit na interface, PyFiglet no banner.

```bash
pip install -r requirements.txt
```

```bash
cp .env.example .env   # coloque sua OLLAMA_API_KEY (ollama.com → Settings → Keys)
```

```bash
python main.py
```

Na CLI: `/status` mostra a telemetria e os alertas, `/about`, `/help`, `/clear`, `/exit`; qualquer outro texto vira pergunta para a ARIA.

## Como funciona

- `src/telemetria.py` gera as leituras de 5 parâmetros (latência, throughput, saúde da antena, beam steering, temperatura do transponder), com 20% de chance de anomalia em cada um.
- `src/alertas.py` classifica cada valor pela faixa normal antes de chamar o modelo.
- `src/engine.py` monta o prompt com a leitura atual e as últimas 5 leituras e chama o modelo com streaming.
- `prompts/system_prompt.md` define a resposta em 4 partes (diagnóstico → severidade → impacto terrestre → recomendação) e traz 4 exemplos few-shot: normal, atenção isolada, atenção múltipla e crítico.

O trabalho entregue na FIAP, com proposta de valor e modelo de negócio, está em [docs/entrega-fiap.md](docs/entrega-fiap.md).

## Limitações

- A telemetria é simulada: não conecta a nenhum satélite real.
- O modelo roda no **Ollama Cloud**, não localmente: precisa de internet e de uma chave de API, e o plano gratuito tem limite de requisições.
- Não há testes automatizados; os cenários listados em `docs/entrega-fiap.md` (normal, atenção, crítico, pergunta livre) foram conferidos à mão.
- O histórico (últimas 5 leituras) fica só na memória da sessão.
