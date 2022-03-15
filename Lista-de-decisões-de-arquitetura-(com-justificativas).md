### Arquitetura cliente-servidor

Como o objetivo do projeto é criar um serviço online por meio de browsers e de uma API, a equipe decidiu que a arquitetura que possui client-side e server-side é a que melhor se adapta. Dessa forma, conseguiremos dividir os processos em manutenção da informação (servidor) e obtenção de dados (cliente).

Em nossa arquitetura o lado do servidor será desenvolvido utilizando Java + Springboot, já no lado do cliente será feito com JavaScript, HTML5 e CSS.

![image](https://user-images.githubusercontent.com/49925583/158361363-ae8250ad-f185-44c1-b295-a853c9871629.png)

### Model-View-Controller (MVC)

No início estávamos pensando em utilizar o padrão arquitetural MVC para  uma manutenção de aplicação mais fácil e rápida. Porém, identificamos que não seria a abordagem mais correta de acordo com nossa visão e que além disso temos uma experiência maior com a arquitetura cliente-servidor adquirida nos semestres passados.

### Model-View-Presenter (MVP)

Esta arquitetura de software é muito parecida com a MVC, mas pela mesma razão de não escolhermos a MVC decidimos manter a arquitetura cliente-servidor.
