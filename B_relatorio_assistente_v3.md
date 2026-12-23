# Pesquisa final v3 — operação do atendimento CAIXA Cidadão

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


## Complementos motivados pela segunda auditoria

**Horários e acessibilidade.** A auditoria v2 observou que a versão anterior anunciava a inclusão dos horários sem efetivamente detalhá-los. A página da CAIXA apresenta atendimento eletrônico todos os dias, 24 horas, e atendimento humano de segunda a sexta, das 8h às 21h, e sábado, das 10h às 16h. A CAIXA também divulga canais de acessibilidade, incluindo atendimento para pessoas surdas ou com deficiência auditiva. A disponibilidade e a capacidade de resolver a consulta específica devem ser verificadas; a pesquisa não observou uma chamada. [Telefones CAIXA](https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx)

**Normas e bastidores institucionais.** A auditoria pediu recuperar a [Lei 7.998/1990](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm) e detalhar a [Resolução CODEFAT 957/2022](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf). No texto original da resolução, o art. 12 descreve a primeira disponibilização após 30 dias do requerimento e as seguintes em intervalos de 30 dias, com referência à emissão anterior. A auditoria apontou uma possível divergência com a redação do FAQ sobre o marco das parcelas seguintes; a interpretação e eventuais alterações posteriores permanecem para verificação. O art. 21 trata de disponibilidade para saque por 67 dias e devolução conforme as condições normativas. Não se trata de cálculo individual de pagamento.

Os arts. 64 e 65 da resolução original descrevem repasses do FAT ao agente pagador, identificam a CAIXA como agente pagador e preveem processamento de documentos de seguro-desemprego em lotes pelo ministério e informação de documentos pagos e não pagos pelo agente. Esses fatos descrevem o suporte institucional ao programa. O caminho desses dados até uma resposta da URA permanece desconhecido e não deve ser representado como integração comprovada.

**Riscos e fontes.** A auditoria v2 pediu ligar risco, etapa e evidência necessária. Na localização do canal, uma orientação difícil de encontrar pode levar a consulta incorreta; seria preciso observar usuários para verificar ocorrência. Na escuta, dificuldade de compreender mensagens pode exigir repetição; seria preciso examinar o menu e seus recursos de acessibilidade. No encerramento, a falta de informação clara pode deixar a consulta não resolvida; seria preciso observar a chamada ou entrevistar o trabalhador. Todos são riscos hipotéticos, sem taxa medida. A CAIXA é fonte primária para canais que divulga, o MTE para sua carta de serviço, e a resolução para regras institucionais; nenhuma delas, por si, demonstra o fluxo telefônico específico.

**Camadas separadas.** Em resposta à auditoria, a estrutura a ser decidida na entrevista terá cinco linhas: evidências perceptíveis, ações do cidadão, frontstage, backstage e suporte. As etapas seguem a tabela anterior. A evidência de cada célula deve ser identificada como publicada, escolhida para análise ou ainda desconhecida; uma linha de visibilidade separa frontstage e backstage. A pessoa de apoio é opcional e a conexão com um sistema de parcelas permanece hipótese.

**Competências.** O [FAQ da CAIXA](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx) é a fonte da orientação de procurar o MTE para dúvidas sobre concessão e valor; a [página do 158](https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2023/marco/central-alo-trabalho-158) documenta esse canal. A jornada principal escolhida continua encerrando na ligação à CAIXA, sem supor transferência automática.

## Matriz preliminar das cinco camadas por etapa

Em resposta ao pedido da segunda auditoria, esta matriz separa efetivamente as camadas para as cinco etapas da pesquisa, sem atribuir realidade observada às hipóteses. As fontes documentais foram consultadas em **19/12/2026**; a auditoria registrou que algumas páginas da CAIXA só puderam ser lidas por trechos indexados. Legenda: D = informação institucional documentada; E = escolha analítica do percurso; ? = informação a verificar por observação ou entrevista.

| Camada | 1. Dúvida | 2. Canal | 3. Ligação | 4. Consulta | 5. Encerramento |
|---|---|---|---|---|---|
| Evidência perceptível | E: necessidade do trabalhador | D: orientação publicada | E: telefone e áudio | ?: mensagem específica | E: resposta ou ausência |
| Ações do cidadão | E: quer saber da parcela | E: consulta página | E: liga | E: busca informação | E: escuta ou encerra |
| Frontstage | — | D: página da CAIXA | D: atendimento eletrônico geral | ?: opções e eventual atendente | ?: resposta específica |
| Backstage | — | ?: manutenção da orientação | ?: operação da chamada | ?: consulta interna de dados | ?: tratamento interno |
| Suporte | D: MTE e CAIXA no programa | D: canal institucional divulgado | ?: suporte técnico específico | D: processamento institucional; conexão com URA desconhecida | ?: suporte à resolução |

O blueprint construído depois da entrevista detalha essas células a partir das decisões do estudante. A matriz acima é a pesquisa preliminar e suas células marcadas com interrogação seguem abertas; ela não prova que ocorreu determinada ação em uma chamada.

## Atores das transições e questões abertas

A segunda auditoria pediu identificar os atores de cada transição. Este quadro usa as etapas da pesquisa e distingue conexões documentadas de possibilidades ainda não observadas; as decisões finais do estudante constam da entrevista e do blueprint.

| Transição entre etapas | Atores ou elementos | Relação e situação da evidência |
|---|---|---|
| Dúvida → localização do canal | Trabalhador → página da CAIXA | O trabalhador escolhe buscar a orientação na página; a CAIXA publica o canal. A ação de uma pessoa específica é uma escolha do recorte. |
| Localização → ligação | Trabalhador → Atendimento CAIXA Cidadão | O trabalhador usa o telefone divulgado; a ligação individual não foi observada. |
| Ligação → consulta | Trabalhador ↔ atendimento eletrônico / URA | Há atendimento eletrônico geral divulgado. Menu, autenticação e caminho da consulta de parcela permanecem a confirmar. |
| Consulta → eventual atendimento humano | URA → atendente humano | A central anuncia atendimento humano; transferência nesta opção específica é hipótese a confirmar. |
| Consulta → eventual informação de parcela | URA ou atendente → sistema de informações | Existência, identidade e integração do sistema na chamada são hipóteses a confirmar. |
| Consulta → encerramento | Atendimento → trabalhador | A ligação pode terminar com resposta ou sem resposta; o conteúdo de uma ligação real não foi observado. |
| Compreensão da resposta | Pessoa de apoio → trabalhador | Ajuda opcional escolhida pelo estudante; não é uma etapa obrigatória. |
| Suporte institucional ao benefício | MTE ↔ CAIXA como agente pagador | A resolução descreve responsabilidades e informação sobre pagamentos; a ligação direta desse fluxo à URA continua em aberto. |

Fontes para os vínculos documentados: [FAQ CAIXA](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx), [telefones CAIXA](https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx) e [Resolução CODEFAT 957/2022, arts. 64 e 65](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf). Fontes consultadas em 19/12/2026, com a limitação de acesso às páginas CAIXA registrada na auditoria.

## Acessibilidade — esclarecimento da auditoria

Em resposta à segunda auditoria, a CAIXA divulga atendimento para pessoas surdas ou com deficiência auditiva e uma opção de interpretação em Libras por outro meio. A existência dessas opções gerais não comprova que atendam à consulta específica de uma parcela. A acessibilidade do percurso completo pelo 0800, incluindo o conteúdo e a navegação da URA de seguro-desemprego, permanece desconhecida e precisa de observação ou confirmação junto à CAIXA. [Telefones e canais CAIXA](https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx)
