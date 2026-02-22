# Calculadora Finanças

Aplicação Rails simples com uma calculadora financeira (sistemas PRICE e SAC).

Requisitos

- Ruby 3.3+ (conforme ambiente)
- Bundler

Instalação

```bash
bundle install
bin/rails db:create db:migrate
```

Executando localmente

```bash
bin/rails server
# Acesse http://localhost:3000 para usar a calculadora
```

Testes

```bash
bin/rails test
```

Observações

- A página inicial já está configurada para a calculadora (`dashboard#index`).
- Para problemas com gems, rode `bundle update` ou verifique a versão do Ruby.
