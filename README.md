![Clarice TV](documentacao/imagens/capa.png)

# Clarice TV

TV aberta brasileira no celular e na TV Box, feita para quem não quer aprender aplicativo novo: letra grande, um toque e o canal está no ar.

| | |
| :-- | :-- |
| Aparelhos | Celular, tablet, Android TV e TV Box, com Android 7 ou mais novo |
| Preço | Grátis, sem anúncio próprio e sem cadastro |
| Atualização | Sozinho, pelo próprio aplicativo |
| Licença | [MIT](LICENSE), para o conteúdo deste repositório |

### [Baixar o aplicativo](https://github.com/caducosilva/clarice-tv/releases/latest)

<p>
  <img src="documentacao/imagens/tela-1.png" width="260" alt="Canais no celular">
</p>

## Instalar

1. No aparelho, abra o link acima e toque em `CLARICE_TV_1.4.0.apk`.
2. O Android pergunta se pode instalar aplicativos do navegador. Permita.
3. Abra o **Clarice TV**.

Quem tem a versão 1.3.0 ou anterior precisa instalar a versão atual à mão, uma única vez. As próximas chegam sozinhas.

## Usar

| No celular | No controle da TV |
| :-- | :-- |
| Toque no canal para assistir | Setas escolhem, **OK** entra |
| Deslize para ver a lista | Cima e baixo trocam de canal |
| Deite o aparelho para ver em tela cheia | **OK** abre a lista de canais |
| **Voltar** retorna aos canais | O número digitado vai direto ao canal |

## Como funciona

```text
 abre o aplicativo
        |
        +---->  canais.json    lista de canais mais nova
        |
        +---->  update.json    há versão nova? oferece instalar
        |
        v
 escolhe o canal
        |
        v
 testa os endereços daquele canal    fica com o que responder primeiro
        |
        v
 no ar                               se travar, passa para o próximo
```

Sem internet no momento da consulta, vale a última lista guardada no aparelho.

## O que há neste repositório

| Arquivo | Função |
| :-- | :-- |
| `canais.json` | Lista de canais que o aplicativo lê ao abrir |
| `update.json` | Versão atual e endereço do instalador |
| [Releases](https://github.com/caducosilva/clarice-tv/releases) | Instaladores |

## Privacidade

O aplicativo não tem conta, não pede dados e não envia nada sobre quem usa. Ele só acessa este repositório, a programação dos canais e o próprio canal escolhido.

## Sobre os canais

Nenhum vídeo é hospedado aqui. A lista aponta para endereços públicos de terceiros, que podem sair do ar sem aviso. Marcas e programação pertencem às emissoras. Se você representa uma delas e quer retirar um endereço, [abra um aviso](https://github.com/caducosilva/clarice-tv/issues) e ele sai.

## Histórico

| Versão | Data | Mudança |
| :-- | :-- | :-- |
| 1.4.0 | 27/12/2026 | Celular com tela nova: canais em lista com o programa do momento, controles fora da imagem e outros canais embaixo do vídeo |
| 1.3.1 | 26/12/2026 | Canais e aplicativo passam a se atualizar por este repositório |
| 1.3.0 | 26/12/2026 | Visual novo, letra maior e canais testados de novo |

## Apoie

Se ajudou, um Pix é bem-vindo: `f74458dc-2a36-49bd-9250-1cef4365ebb8`

Feito por [Carlos Eduardo](https://github.com/caducosilva), sob licença [MIT](LICENSE).
