# Diagrama AS-IS — consulta de parcela do seguro-desemprego

O fluxo corresponde às decisões e aos limites do [blueprint](C_blueprint_asis.md). As setas pontilhadas indicam hipóteses ou relações institucionais de contexto. O conteúdo exato da URA e o acesso ao sistema de parcelas não foram observados.

```mermaid
flowchart LR
    T[Trabalhador quer saber quando receberá] --> P[Consulta página oficial da CAIXA]
    P --> L[Liga para CAIXA Cidadão]
    L --> U[Escuta atendimento eletrônico / URA]
    U -.->|possível encaminhamento a confirmar| A[Atendente humano]
    U -.->|possível consulta a confirmar| S[Sistema de informações sobre parcelas]
    A -.->|possível consulta a confirmar| S
    U -->|mensagem não compreendida: risco hipotético| F[Não consegue avançar]
    U --> R{Encerramento da ligação}
    A --> R
    F --> R
    R -->|central responde| C[Resposta recebida]
    R -->|termina sem resposta| N[Sem resposta]
    C -.->|opcional: ajuda a compreender| AP[Pessoa de apoio]
    X[CAIXA: canal e agente pagador] -.->|suporte institucional| U
    M[MTE: gestão do benefício] -.->|regras e processamento do benefício| X
```

Conforme a rodada 8, **resposta recebida** significa qualquer resposta da central e não garante que a situação da parcela tenha sido esclarecida. A relação de suporte entre o processamento do benefício e a consulta concreta à URA requer verificação.
