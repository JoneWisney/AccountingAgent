# AccountingAgent 0.4

Projeto acadêmico do Grupo JJ — Jone Wisney e José Almeida — para o Ciclo 1 do curso Engenharia de Agentes em Produção (I2A2 Brasil).

O agente recebe uma operação contábil em texto livre, gera um planejamento estruturado com LLM real, executa ferramentas via LangChain, aplica validações determinísticas e registra o lançamento em partidas dobradas no SQLite. A confirmação de persistência inclui leitura independente do banco de homologação.

## Estado da homologação (16/12/2026)

| Operação | Débito | Crédito | Valor | Iterações | Tempo |
|---|---|---|---:|---:|---:|
| A — aluguel | 4.1.2 | 1.1.2 | R$ 2.500,00 | 2 | 6,81 s |
| B — material de escritório | 4.1.1 | 1.1.1 | R$ 480,00 | 2 | 7,80 s |
| C — recebimento de duplicata | 1.1.2 | 1.1.3 | R$ 1.200,00 | 2 | 4,78 s |

- 8/8 testes do Executor e 8/8 testes controlados do Agent Loop aprovados.
- 45/45 critérios contábeis (15 por operação); 61/61 verificações agregadas.
- Três bancos independentes, um lançamento confirmado em cada.
- Débitos e créditos agregados: R$ 4.180,00 em cada lado.
- Tempo total: 19,39 s; média: 6,46 s.
- Auditoria complementar: 3/3 lançamentos revalidados.

Os indicadores são resultados históricos do notebook original, não uma nova execução desta cópia.

## Arquitetura

Entrada em texto livre → Planner → validação do plano e estado → Agent Loop → Executor → ferramentas → SQLite → confirmação independente.

Ferramentas autorizadas:
- `consultar_plano_contas`: sem argumentos; retorna as sete contas disponíveis.
- `registrar_lancamento`: recebe lançamento estruturado; valida e persiste, retornando o identificador ou uma falha.

O Agent Loop permite até 10 iterações, uma ferramenta por iteração e até duas novas tentativas de correção para falhas recuperáveis. Registros incertos ou confirmados não são repetidos dentro da mesma execução.

## Como executar no Google Colab

1. Abra `notebooks/AccountingAgent_0_4.ipynb` no Colab (Arquivo → Fazer upload de notebook) e use um ambiente CPU.
2. Crie o segredo `OPENAI_API_KEY` no painel Segredos e autorize o acesso pelo notebook. Não cole a chave em células, arquivos, commits ou saídas.
3. Execute as células de identificação do ambiente e instalação. Para tentar reproduzir as versões registradas, em vez de atualizar as dependências indiscriminadamente, instale em uma célula temporária:
   ```python
   %pip install langchain-core==1.9.5 langchain-openai==1.8.10 openai==2.54.0 pydantic==2.14.4 jedi==0.20.2
   %pip check
   ```
   Pule as duas células de instalação originais caso tenha usado as versões acima; execute a célula de verificação das importações. Reinicie o runtime se solicitado e continue a partir da configuração da chave.
4. Execute os blocos na ordem, acompanhando cada relatório. O identificador de modelo preservado no notebook é `gpt-6-luna`, conforme a execução original. O acesso depende da conta de API. Chamadas reais podem gerar custos; não execute todas as células automaticamente.
5. Os blocos de testes determinísticos e simulados não precisam de novas chamadas durante seus respectivos testes, mas alguns blocos anteriores e posteriores fazem chamadas reais.
6. Execute as operações de homologação uma vez cada e salve o JSON e os logs antes de encerrar a sessão. SQLite e saídas temporárias podem desaparecer quando o runtime for descartado.
7. Caso não esteja no Colab, os downloads em `google.colab.files` não se aplicam; este projeto foi homologado no Colab, não como script CLI ou serviço de produção.

## Estrutura

- `notebooks/`: notebook de publicação, com código e Markdown preservados e saídas removidas.
- `evidencias/`: JSON original de homologação e saídas textuais selecionadas do notebook.
- `docs/`: revisão técnica e checklist de entrega.
- `requirements.txt`: versões diretas observadas; não é lockfile de dependências transitivas.
- `.env.example`: nome da variável, sem chave. O código não faz leitura automática de .env.
- `.gitignore`: ignora credenciais, bancos e logs gerados.

## Limitações

Escopo acadêmico de sete contas; proteção de duplicidade por execução, não entre execuções independentes. Falhas do Agent Loop foram testadas com respostas simuladas. A evidência registra as ações, resultados e lançamentos, não os payloads completos da API nem o consumo de tokens. A estrutura de publicação não foi executada novamente com a API; não se trata de uma certificação de segurança ou prontidão de produção.

## Origem e entrega

Adaptado do material da Aula 1 do I2A2. O enunciado informa que o código do curso é disponibilizado sob licença MIT; a licença MIT existente no repositório foi preservada. O relatório acadêmico completo, com contatos de inscrição, é mantido separadamente para entrega ao instrutor. A publicação e a tag final dependem do responsável pelo repositório.
