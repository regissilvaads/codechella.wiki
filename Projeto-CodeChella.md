# Introdução

Objetivo é construir uma API reativa para atender um site de eventos onde haverá venda de ingressos. Nosso objetivo é que a programação de mudança ocorra em tempo real para a clientela a cada venda de ingresso. Assim, a pessoa que está na fila aguardando para comprar seu ingresso saberá em que posição está e se, eventualmente, o ingresso foi esgotado. A ideia é proporcionar interação em tempo real com requisições assíncronas e não bloqueantes.

# Primeira Aula

Conteúdos abordados:

* O paradigma da programação reativa e o padrão Observer;
* A utilização do framework Spring para implementação de aplicações reativas;
* Configuração de um projeto reativo com Spring Webflux e Spring Data R2DBC;
* Configuração da conexão com banco de dados PostgreSQL usando R2DBC;
* Utilização do Flyway para migrações de banco de dados em projetos reativos;
* Implementação de entidades e repositórios reativos no Spring;
* Construção de um controlador reativo e mapeamento de endpoints;
* Configuração e verificação de um endpoint GET para retorno de stream de eventos reativos.

# Segunda Aula

Conteúdos abordados:

* Utilizar @Service para desacoplar lógica de negócios do controlador;
* Aplicar injeção de dependência com @Autowired ou via construtor;
* Encapsular dados com DTO e converter entidades em DTOs;
* Transformar entidades em DTOs usando map do Flux;
* Implementar endpoints GET com @GetMapping e usar @PathVariable para capturar parâmetros de URL;
* Manejar respostas HTTP com Mono.error e ResponseStatusException para tratamento de erro;
* Criar endpoints para cadastro e exclusão de recursos com @PostMapping e @DeleteMapping.