# Canal de Ética · fluxo da informação

Como uma denúncia anônima vai da tela do denunciante até o comitê de ética. O conteúdo **não é guardado**: ele passa pela aplicação e segue direto por e-mail ao grupo responsável.

```mermaid
flowchart LR
    U["👤 Denunciante"] -->|"relato + anexos"| W["Página do canal"]
    W --> API["API do canal<br/>valida e limpa anexos"]

    subgraph AWS["AWS"]
        DB[("DynamoDB<br/>só protocolo e<br/>hash da senha")]
        PS["Parameter Store<br/>quem recebe"]
        SES["SES<br/>envio do e-mail"]
    end

    API -->|"registro mínimo"| DB
    API -->|"consulta destinatários"| PS
    API -->|"denúncia completa"| SES
    SES -->|"não envolve o comitê"| C["📥 Comitê de ética"]
    SES -->|"envolve o comitê<br/>ou a diretoria"| A["📥 Grupo alternativo"]
    API -.->|"protocolo e senha"| U
```

- O relato e os anexos existem só **em memória** durante o envio; depois disso, a única cópia é a do e-mail.
- Com o protocolo e a senha, o denunciante pode voltar e enviar complementos, que seguem para o mesmo grupo.
