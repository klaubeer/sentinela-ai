# sentinela-ai SDK

SDK Python para observabilidade e avaliação de LLMs em produção.

## Instalação

```bash
pip install git+https://github.com/klaubeer/sentinela-ai.git#subdirectory=sdk
pip install "sentinela-ai[langchain] @ git+https://github.com/klaubeer/sentinela-ai.git#subdirectory=sdk"  # com suporte a LangChain
```

## Uso básico

```python
from sentinela import Sentinela

sentinela = Sentinela(api_key="sk-...", projeto="meu-projeto")

@sentinela.observe()
def minha_funcao(pergunta):
    ...
```

## Integração com LangChain

```python
from sentinela.integracoes.langchain import SentinelaCallbackHandler

handler = SentinelaCallbackHandler(projeto="meu-projeto", nome="meu-agente")
chain.invoke(input, config={"callbacks": [handler]})
```
