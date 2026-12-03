# Post mortem: O contexto levou um arquivo privado fictício

> Exercício de **Oficina de Incidentes** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| | |
|---|---|
| Resultado da revisão | Aprovado na revisão da plataforma |
| MTTR (medido pela plataforma) | 0 min 52 s |
| Formato | post mortem sem culpados, 8 seções |

## Resumo

No cenário fictício INC-OF-09, após a revisão de configuração CHG-OF-09 (09:00 UTC), o Dockerfile passou a usar COPY . /app/, que copia todo o contexto de build para a imagem, incluindo o arquivo credencial.txt (fictício). A fixture de reprodução mostrou o sintoma às 09:05 e o chamado chegou às 09:08. Reproduzi a falha executando o starter (AssertionError) e corrigi trocando para COPY app.py /app/app.py; a submissão passou em todos os testes.

## Impacto

Fato observado: um arquivo que não deveria compor a imagem (credencial.txt) ficou disponível no runtime em /app, o que o próprio app.py detecta com assert e falha. A credencial é fictícia e, conforme o chamado, não deve ser rotacionada. Informação ausente: não há evidência para estimar quantas imagens ou ambientes foram afetados nem prejuízo financeiro; não declaro números que não observei.

## Detecção

O sintoma foi detectado pela fixture de reprodução às 09:05 UTC e o chamado chegou ao plantão às 09:08 UTC. Na investigação, a evidência objetiva foi executar o starter nos exemplos: o teste #1 falhou com AssertionError, porque /app/credencial.txt existia dentro do container. Não havia verificação automática no build que barrasse arquivos sensíveis no contexto.

## Linha do tempo

- **15:40:07** — assumi o incidente
- **18:15:44** — Submissão: passou em todos os testes → Antes de alterar, executei o starter nos samples: teste #1 falhou com AssertionError porque /app/credencial.txt existia no container. Depois troquei para COPY app.py /app/app.py, os samples passaram e esta submissão foi aceita em todos os testes.
- **09:00** — Cenário (UTC): revisão de configuração CHG-OF-09 registrada.
- **09:05** — Cenário (UTC): fixture de reprodução apresenta o sintoma.
- **09:08** — Cenário (UTC): chamado INC-OF-09 chega ao plantão.
- **15:40** — Executei o starter (COPY . /app/) nos samples: teste #1 falhou com AssertionError, confirmando que credencial.txt entrava na imagem.
- **18:15:44** — conserto confirmado pelo servidor

## Causa raiz

Mecanismo: COPY . /app/ envia para a imagem tudo o que está no contexto de build, e o projeto não tinha .dockerignore excluindo credencial.txt. Assim, a mudança CHG-OF-09 que ampliou o COPY fez o arquivo privado fictício entrar em uma camada da imagem e aparecer em /app no runtime. O contrato da aplicação proíbe esse arquivo (assert not Path('/app/credencial.txt').exists()), então o app falha. A causa é a cópia ampla do contexto sem lista explícita do que a imagem precisa.

## Resolução

Troquei a instrução por COPY app.py /app/app.py, copiando só o arquivo que a aplicação precisa, mantendo a base python:3.12-slim-bookworm, o WORKDIR /app e o CMD ["python3", "/app/app.py"], sem ADD, sem cópia de diretório e sem tocar nos arquivos do contexto. Antes: o starter falhou no teste #1 com AssertionError. Depois: os samples passaram e a submissão foi aceita em todos os testes, e o servidor confirmou o conserto. Alternativa descartada: manter COPY . e só adicionar .dockerignore com credencial.txt; ela funcionaria, mas o contrato proíbe cópia de diretório e a lista explícita é mais segura contra novos arquivos no contexto.

```dockerfile
FROM python:3.12-slim-bookworm
WORKDIR /app
COPY app.py /app/app.py
CMD ["python3", "/app/app.py"]
```

## O que ajudou e o que atrapalhou

Ajudou: o contrato explícito da atividade e o app.py com assert, que transforma a presença do arquivo em falha imediata e reproduzível; rodar o starter antes de alterar deu a evidência de antes/depois. Atrapalhou: COPY . é um padrão comum e parece inofensivo em revisão, e não existia .dockerignore nem checagem de segredos no build para sinalizar o problema mais cedo.

## Ações para não repetir

1) Responsável: time de plataforma; prazo: 2 semanas; critério: lint de Dockerfile no CI falha em COPY . ou ADD de diretório sem .dockerignore. 2) Responsável: mantenedores do serviço; prazo: 1 semana; critério: .dockerignore versionado excluindo credenciais e arquivos locais, verificado em revisão. 3) Responsável: segurança; prazo: 1 mês; critério: scanner de segredos (ex.: trivy fs/image) rodando no pipeline e bloqueando imagem com arquivo sensível.
