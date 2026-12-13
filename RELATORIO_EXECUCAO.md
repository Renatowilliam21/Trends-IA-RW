# Relatório de execução

Projeto P0: Primeiro fluxo com LLM. Repositório: https://github.com/Renatowilliam21/Trends-IA-RW

Vídeo de demonstração: https://www.youtube.com/watch?v=v_Y4y6gflCs

Autor: Renato William Rodrigues de Souza

## 1. Problema e solução

**Necessidade.** Estudantes e servidores do IFCE têm dificuldade para localizar regras em
documentos institucionais longos, como o Regulamento da Organização Didática (ROD).

**Usuário e resultado esperado.** Quem tem uma dúvida pontual (média para aprovação, prazo
de segunda chamada, trancamento) recebe uma resposta curta, baseada só no trecho do ROD
informado, com o artigo de origem citado. Se a informação não está no trecho, a aplicação
diz que não encontrou, em vez de inventar.

**Solução.** Aplicação de linha de comando em Python. Ela recebe um arquivo de texto com um
trecho do ROD e uma pergunta, monta a solicitação, chama a API Chat Completions da OpenAI
com `requests` e mostra a resposta. A organização do código está no README (um módulo por
responsabilidade).

**Por que usar um LLM.** A dúvida chega em linguagem livre ("tirei 5,6, o que acontece?")
e a resposta exige cruzar parágrafos e incisos do regulamento. Uma busca por palavra-chave
devolveria o trecho inteiro e deixaria a interpretação para o usuário. O LLM interpreta a
pergunta e sintetiza a regra. O risco de erro é tratado com instrução de responder só com
o trecho, citação obrigatória do artigo e frase fixa quando a informação não existe, o que
permite ao usuário conferir no texto original.

## 2. Evolução por nível

| Nível | O que foi entregue | Onde está |
| --- | --- | --- |
| Básico | Primeiro script que envia pergunta e trecho do ROD ao LLM por API REST. A primeira versão usou o Gemini (branch `gemini`, mantida) e foi migrada para a OpenAI | commits `25b0434`, `afbf6d8`, `bd94757` (README, decisões, testes e `.env.example` adaptados) |
| Intermediário | Separação em módulos (`entrada`, `config`, `solicitacao`, `cliente`, `resposta`, `apresentacao`), tratamento das falhas previstas, testes por módulo e testes reais opcionais | PR #2 (`feature/intermediario`), tag `p0-intermediario` |
| Avançado | Parâmetros de geração em `configuracao.toml`, registro de execução sem dados sensíveis, documentação de instalação no Windows, decisões e validação em ambiente limpo | PR #4 (`feature/avancado`), tag `p0-avancado` |

O PR #3 (`openai`) integrou a versão OpenAI à `main`. O histórico completo mostra os três
níveis como commits separados e merges por pull request.

## 3. Decisões técnicas

1. **API REST direta, sem SDK.** Usei `requests` para que o código mostre o endpoint, os
   cabeçalhos, o corpo e os códigos de status, que é o foco do projeto. O custo é ter de
   tratar manualmente as falhas de rede e HTTP.
2. **Troca do Gemini pela OpenAI.** A primeira versão usava o Gemini. Migrei para a OpenAI
   e mantive a branch `gemini` como registro. A organização em módulos limita a troca de
   provedor a `config.py`, `solicitacao.py`, `cliente.py` e `resposta.py`.
3. **Limite de tokens de 2048.** Em modelos com raciocínio, os tokens de pensamento contam
   no limite de saída. Um limite baixo pode produzir resposta vazia, então fixei um valor
   folgado e tratei a resposta vazia como erro.
4. **Proteção da credencial.** A chave vem só do `.env` (no `.gitignore`) ou do ambiente. O
   `config.py` valida o formato antes de qualquer chamada e nenhuma mensagem, `repr` ou log
   mostra a chave. O repositório traz apenas o `.env.example` com a chave vazia.
5. **Registro sem dados pessoais.** O log guarda modelo, tamanhos, status HTTP, latência,
   tokens e tipo do erro. Não guarda pergunta, trecho, resposta, chave nem caminho de
   arquivo, porque a pergunta de um aluno pode conter dado pessoal. Testes automatizados
   verificam isso.

Demais decisões e justificativas estão em `docs/decisoes.md`.

## 4. Evidências de validação

Resultados detalhados em `docs/testes.md` e `docs/validacao-ambiente.md`.

| Cenário | Como foi verificado | Resultado |
| --- | --- | --- |
| Entrada válida | Execução real (M1, M2, M4, M5) e teste real automatizado | Resposta correta com artigo citado |
| Entrada vazia | `test_entrada.py` e execução manual | Envio impedido, mensagem "A pergunta não pode estar vazia." |
| Credencial ausente | `test_config.py`, execução manual e validação em ambiente limpo | "Credencial ausente", código 1, sem exibir dados sensíveis |
| Credencial inválida | Formato incorreto (M9) e recusa 401/403 em `test_cliente.py` e teste real | Execução termina com mensagem, sem traceback |
| Falha de comunicação | `test_cliente.py` (timeout, sem conexão, indisponibilidade) e chave falsa sem rede | "Sem conexão com o serviço", código 1 |
| Teste sem chamada real | `python -m pytest` (73 testes no Linux, 74 no Windows), com `requests.post` substituído | Passam sem rede e sem chave |
| Ambiente limpo | Linux (Python 3.11 e 3.13) e Windows (Python 3.14), clone novo seguindo o README | Instalação e testes OK |
| Proteção de segredo | `.gitignore`, `.env.example` vazio, `test_registro.py` e busca por padrões `sk-` no histórico | Nenhuma chave encontrada |

Execuções reais com o modelo `gpt-5.6-terra` (15/11/2026), conferidas contra o ROD:

| Caso | Pergunta | Resultado |
| --- | --- | --- |
| M1 | Média mínima para aprovação direta | Correto (MP 7,0 e 75%, Art. 99) |
| M2 | Cálculo da média parcial | Correto (pesos 2 e 3, Arts. 97 e 98) |
| M3 | "Tirei MP 5,6. O que acontece?" | Correto, com ressalva: cobriu dois tipos de curso e não citou o § 5º |
| M4 | Prazo da segunda chamada | Correto (5 dias letivos, Art. 110) |
| M5 | Trancamento de disciplina | Correto (Art. 155 e parágrafos) |
| M6 | Valor da bolsa de monitoria (fora do trecho) | Frase fixa "Não encontrei essa informação no trecho fornecido." |

## 5. Falhas encontradas e correções

- **Extração do PDF.** A extração de texto perdeu o denominador das fórmulas de MP e MF.
  Reescrevi as fórmulas manualmente, conferindo com o PDF original.
- **Linha solta no terminal.** Com a credencial ausente, aparecia a linha `falha
  tipo=ErroConfiguracao` antes da mensagem de erro. Os testes não pegaram porque o pytest
  captura logs. Corrigi com um handler nulo em `registro.py` e criei um teste que executa o
  programa em processo separado.
- **Resposta ampla no caso M3.** A pergunta não informava o tipo de curso e o modelo
  respondeu para os dois. Está correto, mas menos objetivo.
- **Acentos no PowerShell.** Ao redirecionar a saída, os acentos podem aparecer trocados.
  Resolvi com `$env:PYTHONUTF8 = "1"`, documentado no `docs/testes.md`.
- **Tempo dos testes reais.** Três chamadas levaram 134 s no total, enquanto uma chamada
  isolada levou 3,6 s. Não investiguei a causa.

## 6. Limitações

- O trecho inteiro vai no prompt, com limite de 60 mil caracteres. Não há busca em vários
  documentos nem leitura de PDF.
- A conferência das respostas foi feita em seis casos reais. Isso não permite afirmar uma
  taxa de acerto.
- O LLM pode errar ou omitir parágrafos relevantes (como no M3). O usuário deve conferir o
  artigo citado.
- O ROD usado é o de 2015 (Resolução Consup nº 35) e pode ter sido alterado.
- Não há controle de custo além do limite de tokens e do tamanho do trecho.

## 7. Uso de IA no desenvolvimento

Usei o Claude (Anthropic) em conversa de chat com acesso a terminal. Eu defini o problema, o
recorte do escopo e os requisitos. O Claude escreveu o código, os testes e a documentação a
partir dessas instruções, nos três níveis, e extraiu os trechos do ROD a partir do PDF.
Detalhes em `docs/uso-de-ia.md`.

O que eu verifiquei: rodei os testes no meu computador (Windows), fiz as execuções reais com
a API e conferi cada resposta contra o texto do ROD. O que precisou de correção está na
seção 5.

## 8. Reflexão final

O que funcionou foi dividir a aplicação em módulos pequenos e escrever os testes simulados
junto com cada um. Isso permitiu cobrir credencial ausente, credencial inválida, falha de
comunicação e resposta vazia sem gastar chamadas à API, e ainda deixou a troca do Gemini
pela OpenAI localizada.

O limite principal é a confiança nas respostas. Seis perguntas conferidas por mim mostram
que o fluxo funciona, mas não medem a qualidade em geral, e o caso M3 mostrou que o modelo
pode responder certo e ainda assim omitir um parágrafo relevante. A aplicação reduz esse
risco ao exigir a citação do artigo, mas não o elimina.

Sobre a IA: ela acelerou o código, os testes e a documentação, mas dois erros só apareceram
porque conferi o resultado por conta própria: as fórmulas truncadas pela extração do PDF e a
linha solta no terminal, que os testes automáticos não pegavam. Em um próximo projeto,
definiria os casos de avaliação antes de implementar e mediria a qualidade com um conjunto
maior de perguntas.
