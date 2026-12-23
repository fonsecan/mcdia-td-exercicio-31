# Pesquisa revisada v2 — operação do atendimento CAIXA Cidadão

Versão do assistente de pesquisa no Codex de 19/12/2026, elaborada após a auditoria v1 do GPT-6.2 Sol. A consulta é sobre a situação de uma parcela do seguro-desemprego do trabalhador formal, pelo 0800 726 0207. A pesquisa não observou chamadas, portanto as ações internas da URA são desconhecidas.

## Serviço, canal e regras publicadas

O serviço de seguro-desemprego é atribuído ao MTE na carta do gov.br. O trabalhador pode acompanhar informações sobre valor, parcelas e datas de liberação no portal gov.br e na Carteira de Trabalho Digital. A CAIXA informa a possibilidade de consultar a situação da parcela no Atendimento CAIXA Cidadão. A central tem atendimento eletrônico contínuo e atendimento humano em horários publicados; a disponibilidade humana geral não comprova a possibilidade de atendimento humano para cada opção da URA. [Serviço gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego) · [FAQ CAIXA](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx) · [Telefones CAIXA](https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx)

A auditoria v1 identificou a Resolução CODEFAT 957/2022 como fonte para o processamento do benefício. A norma descreve a CAIXA como agente pagador e prevê comunicação entre MTE e agente pagador. Essas regras mostram suporte institucional ao benefício, mas não identificam o banco de dados ou a integração consultada durante uma ligação. A auditoria encontrou aparente diferença entre a referência temporal de parcelas posteriores na resolução e no FAQ da CAIXA; a interpretação e a vigência aplicável permanecem em aberto, sem prometer uma data ao cidadão. [Resolução CODEFAT 957/2022](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf)

## Jornada e cinco camadas

| Etapa pela ótica do trabalhador | Evidência perceptível e ação | Frontstage | Backstage e suporte |
|---|---|---|---|
| 1. Identificar a dúvida | Pessoa quer saber a data da parcela. O motivo é a necessidade escolhida para o estudo. | Ainda não há contato observado. | MTE e CAIXA participam do serviço conforme normas e páginas citadas; não se conhece a operação de uma consulta específica. |
| 2. Encontrar o canal | Consulta a orientação pública e identifica o telefone. | Página pública da CAIXA. | Publicação e manutenção da orientação são necessárias, mas seu processo interno não foi documentado aqui. |
| 3. Fazer a ligação | Usa o telefone e escuta o atendimento. | Atendimento eletrônico informado pela CAIXA. Menus específicos estão abertos. | Telefonia e sistemas podem sustentar a chamada; arquitetura e fornecedor são desconhecidos. |
| 4. Buscar a situação | Tenta consultar a parcela; uma pessoa de apoio pode ajudá-lo. | Resposta eletrônica ou humana específica ainda não observada. | O sistema hipotético de informações sobre parcelas e a passagem entre URA e atendente foram escolhidos no 2.1 como relações a confirmar. |
| 5. Encerrar | Recebe informação ou encerra sem resposta clara. | Resposta, se disponível, é percebida pelo usuário. | Tratamento de uma consulta não resolvida e sistemas consultados permanecem desconhecidos. |

A linha de interação separa as ações do usuário do contato com o serviço. A linha de visibilidade separa o que o cidadão percebe das atividades de bastidor. A linha de interação interna separa as ações de atendimento invisíveis ao usuário dos processos institucionais e técnicos de apoio. Os processos normativos e de pagamento não devem ser confundidos com uma chamada comprovada a um sistema interno.

## Riscos, perguntas e resposta à auditoria

Riscos hipotéticos são não localizar o canal, não compreender uma mensagem ou terminar a chamada sem informação suficiente; seus impactos possíveis são atraso ou necessidade de nova tentativa. Não há dados aqui sobre frequência ou ocorrência. A restrição de horário humano é publicada, mas sua consequência para esta opção específica não foi observada. Falhas de base, tempos de espera, autenticação e encaminhamento não podem ser declarados como fatos sem fonte ou observação.

A auditoria v1 pediu: (1) registrar horários gerais da central, agora incluídos; (2) examinar norma e ressalvar a divergência de referência temporal, tratadas acima; (3) descrever suporte institucional sem inventar integração; (4) distinguir competência da CAIXA e do MTE, com canais alternativos como contexto; (5) recuperar pessoa de apoio e sistema hipotético do 2.1; e (6) cruzar etapas, camadas e riscos. Sobre os limites de competência, a CAIXA remete dúvidas de concessão e valor ao MTE; o canal 158 é uma alternativa externa, sem transferência automática comprovada. [Central 158](https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2023/marco/central-alo-trabalho-158)

Para a entrevista: onde termina a jornada? Que elementos são realmente visíveis? A ajuda da pessoa de apoio é opcional? Como representar um sistema interno não confirmado? Qual risco faz sentido examinar? O que seria uma resposta suficiente? As fontes oficiais descrevem as regras e os canais anunciados, mas a configuração da central exige observação ou entrevista com seus operadores. A auditoria informou limitação ao abrir diretamente páginas da CAIXA e utilizou trechos indexados; isso deve ser considerado na verificação.

## Complemento após a prévia do Autograde

Este complemento foi acrescentado depois da auditoria v2 e da redação da v3, para registrar detalhes da auditoria v1 que a prévia considerou insuficientemente tratados. A auditoria v2 analisou a versão anterior deste arquivo.

Em consulta em 19/12/2026 à [página de telefones da CAIXA](https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx), a auditoria encontrou atendimento eletrônico 24 horas, todos os dias, e atendimento humano de segunda a sexta, das 8h às 21h, e sábado, das 10h às 16h. A opção específica para seguro-desemprego e a passagem ao atendente continuam sem observação direta.

Na [Resolução CODEFAT 957/2022](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf), consultada em 19/12/2026, o art. 21 descreve prazo de 67 dias de disponibilidade para saque, sujeito às condições normativas. O art. 64 identifica a CAIXA como agente pagador e prevê transferência de recursos do FAT; o art. 65 descreve emissão de documentos em lotes pelo ministério e informação dos pagamentos e não pagamentos pelo agente pagador. Esse suporte ao programa é documentado; a ligação desse fluxo à URA específica permanece desconhecida. A divergência temporal identificada na auditoria entre resolução e FAQ permanece pendente de interpretação e verificação da redação vigente.

| Etapa | Ação e transição entre atores | Evidência ou lacuna | Risco e impacto possível |
|---|---|---|---|
| Encontrar telefone | Trabalhador consulta a orientação da CAIXA. | [D] [FAQ CAIXA](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx), consulta da auditoria em 19/12/2026 por resultados indexados. | [Hipótese] Não localizar o canal pode atrasar a consulta. |
| Ligar | Trabalhador contata a central; a CAIXA disponibiliza atendimento eletrônico. | [D] Página de telefones; menus específicos não observados. | [Hipótese] Dificuldade de ouvir ou compreender uma mensagem pode impedir avanço; seria necessário observar uma chamada. |
| Buscar a situação | Trabalhador tenta consultar a parcela; um atendente ou sistema pode participar. | [D] FAQ indica o canal de consulta; [lacuna] transferência e acesso ao sistema não confirmados. | [Hipótese] A consulta pode não esclarecer a situação; requer verificação com usuários ou operadores. |
| Encerrar | A central responde ou a chamada termina sem resposta. | [Escolha analítica] Ambos os desfechos foram definidos pelo estudante, sem frequência medida. | [Hipótese] Informação insuficiente pode exigir nova consulta. |

As fontes institucionais documentam o que os órgãos publicam sobre o serviço e os canais; não substituem a observação de uma ligação. Os horários e regras devem ser reconferidos na versão vigente antes de uso prático.

Na redação original do art. 12 da Resolução 957/2022, a primeira parcela é disponibilizada 30 dias após o requerimento, e as seguintes observam intervalos de 30 dias a partir da emissão anterior; alterações posteriores e a diferença indicada pela auditoria em relação ao FAQ precisam ser verificadas. A pessoa de apoio escolhida no exercício 2.1 participa **opcionalmente**, conforme a necessidade do trabalhador.

## Fontes, data e seções consultadas

A data comum de consulta das fontes desta pesquisa e da auditoria é **19/12/2026**. A CAIXA foi verificada pela auditoria em trechos indexados quando a abertura direta falhou; a norma e a carta gov.br foram recuperadas diretamente. A indicação de seção abaixo permite localizar a afirmação, sem presumir que a fonte descreva a operação interna da URA.

| Fonte | Seção pertinente | Uso e limite |
|---|---|---|
| [Serviço de seguro-desemprego no gov.br](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego) | Etapas “Solicitar”, “Acompanhar a liberação” e “Receber”; identificação do órgão responsável. | Canais e responsabilidades divulgados para o serviço; não descreve uma ligação à CAIXA. |
| [FAQ da CAIXA](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx) | Perguntas sobre acompanhamento da parcela, concessão e valor. | Identifica o canal e distingue atribuições; detalhes da navegação telefônica continuam abertos. |
| [Telefones da CAIXA](https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx) | Atendimento CAIXA Cidadão e horários. | Disponibilidade geral anunciada; opção específica do seguro-desemprego ainda não foi observada. |
| [Resolução CODEFAT 957/2022, texto original](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf) | Arts. 12, 21, 64 e 65. | Regras temporais e suporte institucional; a redação vigente e a aparente divergência com o FAQ exigem confirmação. |
| [Central Alô Trabalho 158](https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2023/marco/central-alo-trabalho-158) | Descrição do atendimento e assuntos atendidos. | Canal do MTE para informações; não comprova transferência a partir da CAIXA. |

## Cruzamento de etapas com as cinco camadas

Este quadro completa a solicitação da auditoria v1. **D** indica informação institucional documentada, **E** uma escolha analítica do percurso e **?** uma lacuna não observada. As três linhas divisórias separam ações do cidadão e frontstage, frontstage e backstage, e backstage e suporte, respectivamente.

| Camada / etapa | 1. Dúvida | 2. Localiza canal | 3. Liga | 4. Consulta parcela | 5. Encerra |
|---|---|---|---|---|---|
| Evidências perceptíveis | E: necessidade informada | D: página oficial | E: telefone e áudio | ?: mensagem específica | E: resposta ou ausência |
| Ações do cidadão | E: busca data | E: consulta página | E: faz ligação | E: solicita informação | E: escuta ou encerra; apoio opcional |
| Frontstage | — | D: página da CAIXA | D: atendimento eletrônico geral | ?: opções específicas e eventual atendente | ?: conteúdo da resposta |
| Backstage | — | ?: manutenção da orientação | ?: operação da chamada | ?: consulta interna e sistema usado | ?: registro interno |
| Processos de suporte | D: competências institucionais do benefício | D: canais oficiais divulgados | ?: suporte técnico específico | D: regras do MTE e papel pagador da CAIXA; vínculo com URA desconhecido | ?: suporte à consulta não resolvida |

A tabela contém hipóteses e lacunas a investigar, não uma descrição observada de todos os contatos. O documento final da atividade e o blueprint podem atualizar este quadro segundo as decisões do estudante, mantendo a distinção entre documento, escolha e hipótese.
