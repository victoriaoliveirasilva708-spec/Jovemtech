## SITE DE ACHADOS E PERDIDOS

Site para consultar e registrar objetos achados e perdidos. Os itens encontrados são levados e armazenados na secretaria. 

## Funcionalidades

- Lista de **objetos encontrados** recentemente, com local, data e status.
- Lista de **objetos perdidos**, com último local visto, data e status.
- **Formulário de registro** para cadastrar um objeto achado ou perdido, com nome e telefone de contato opcionais.
- Navegação por menu com links para cada seção e link "Ir para o conteúdo principal" para quem usa teclado.

## Tecnologias

- HTML5 semântico
- CSS3 (variáveis, Flexbox e Grid)
- JavaScript puro, apenas para exibir os erros do formulário

## Estrutura do projeto

achados-e-perdidos/
 index.html    # estrutura, formulário e script de validação
 estilos.css   # tokens, base e componentes
 README.md

## Formulário de registro

| Campo | Tipo | Obrigatório | Validação |
| --- | --- | --- | --- |
| Tipo de registro | `select` | Sim | `required` |
| Nome do objeto | `text` | Sim | `required`, `minlength="3"` |
| Local onde foi achado ou perdido | `text` | Sim | `required` |
| Data da ocorrência | `date` | Sim | `required`, `max` (não aceita data futura) |
| Seu nome | `text` | Não | `autocomplete="name"` |
| Seu telefone | `tel` | Não | `pattern` no formato `(79) 99999-9999` |

Todos os campos têm `label` ligado ao `id` e um `name` para o envio.

### Como os erros funcionam

- O formulário usa `novalidate`: as regras continuam sendo as do HTML, mas a mensagem é exibida pelo script, ao lado do campo.
- Cada mensagem de erro é um `<p role="alert">` ligado ao campo por `aria-describedby`.
- O campo com problema recebe `aria-invalid="true"`, que volta para `false` quando a pessoa corrige.
- Ao enviar com erro, o foco vai para o primeiro campo inválido.
- O sucesso é anunciado em um `<p role="status" aria-live="polite">`.

## Acessibilidade

- `lang="pt-BR"` e um único `h1` na página.
- Regiões semânticas: `header`, `nav`, `main`, `section`, `article` e `footer`.
- `fieldset` e `legend` agrupando os campos do formulário.
- Foco visível com `:focus-visible` em links, botões e campos.
- Contraste de texto acima de 4,5:1 (WCAG AA).
- Status dos itens com cor **e** texto, nunca só cor.
- Respeita `prefers-reduced-motion`.

## Organização do CSS

O `estilos.css` segue três camadas:

1. **Tokens** no `:root`: cores, escala tipográfica em `rem`, escala de espaçamento (`--esp-1` a `--esp-5`) e raios de borda.
2. **Base**: reset com `box-sizing: border-box` e estilos das tags puras.
3. **Componentes**: classes no padrão BEM, como `.cartao`, `.cartao__titulo`, `.menu__link`, `.selo--aguardando`, `.formulario__campo` e `.botao`.

Para mudar a identidade visual, altere os valores do `:root`. Por exemplo, trocar `--cor-primaria` muda o roxo do site inteiro.

## Responsividade

- Os cartões ficam em uma coluna no celular e em duas colunas a partir de 640px.
- Em telas de até 480px, os títulos diminuem e o botão ocupa a largura toda.

## Limitações atuais

- Não há servidor: o envio do formulário é simulado e os dados não são salvos.
- Os cartões de objetos são escritos direto no HTML.
