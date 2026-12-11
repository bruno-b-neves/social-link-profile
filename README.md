# Frontend Mentor — Perfil de links sociais

Solução do desafio [Social links profile](https://www.frontendmentor.io/challenges/social-links-profile-UGjJbCHVoo), do Frontend Mentor. O projeto apresenta um cartão de perfil com foto, nome, localização, uma breve descrição e links para redes sociais.

## Sobre o desafio

O objetivo é reproduzir o layout proposto para dispositivos móveis e desktop, praticando HTML e CSS. O desafio também pede estados de interação ao passar o mouse e ao navegar pelo teclado.

## Implementação

- Cartão centralizado com largura adaptável e ajustes para telas a partir de 1024 px.
- Links para GitHub, Frontend Mentor, LinkedIn, Twitter e Instagram.
- Mudança de cor ao passar o mouse sobre os links em telas a partir de 1024 px.
- Fonte Inter carregada localmente.
- Cores, tipografia e pesos de fonte organizados em variáveis CSS.

Os links usam `href="#"` como destino provisório. O estado de foco ainda utiliza o comportamento padrão do navegador, sem uma estilização específica no CSS.

## Tecnologias utilizadas

- HTML5 para estruturar o conteúdo.
- CSS3 com Flexbox e Grid para organizar o layout.
- Media queries para ajustar o cartão conforme a largura da tela.
- Propriedades personalizadas do CSS para reutilizar os valores visuais.

## Como executar localmente

1. Clone o repositório:

   ```bash
   git clone https://github.com/bruno-b-neves/social-link-profile.git
   ```

2. Acesse a pasta do projeto:

   ```bash
   cd social-link-profile
   ```

3. Abra o arquivo `index.html` no navegador. Se preferir, utilize a extensão Live Server do VS Code para acompanhar as alterações durante o desenvolvimento.

Não é necessário instalar dependências ou executar uma etapa de compilação.

## Estrutura do projeto

```text
social-link-profile/
├── assets/
│   ├── fonts/          # Arquivos locais da fonte Inter e sua licença
│   ├── images/         # Foto do perfil e favicon
│   └── styles/
│       ├── base.css    # Estilos gerais, layout e interações
│       └── token.css   # Fonte e variáveis de cores e tipografia
├── index.html          # Estrutura da página
└── README.md           # Documentação do projeto
```

## Conceitos praticados

O projeto trabalha a estruturação de conteúdo com elementos como `main`, `section` e listas de links. No CSS, utiliza Flexbox para centralização, Grid para distribuição dos elementos e variáveis para manter os valores visuais consistentes.

A separação entre `base.css` e `token.css` facilita a manutenção: as regras de layout ficam em um arquivo, enquanto os valores reutilizáveis de cores e tipografia ficam no outro.

## Próximas melhorias

- Substituir os destinos provisórios pelos endereços reais dos perfis.
- Definir um estado de foco visível com `:focus-visible`.
- Disponibilizar o efeito de hover também em larguras menores.
- Adicionar uma captura de tela da implementação e o endereço da versão publicada.

## Autor e créditos

Desenvolvido por [Bruno Neves](https://github.com/bruno-b-neves).

Desafio e materiais de referência fornecidos pelo [Frontend Mentor](https://www.frontendmentor.io). A licença da fonte Inter está disponível em [assets/fonts/OFL.txt](./assets/fonts/OFL.txt).
