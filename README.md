# Umi — Extensões de Conteúdo

Loja de extensões em português para o aplicativo **Umi** (fork open-source do Animetail/Mihon/Tachiyomi).

**URL do índice (cole esta no Umi):**

```
https://raw.githubusercontent.com/Edward41666/umi-extensoes/main/index.pb
```

O índice é um protobuf `NetworkExtensionStore` (formato de loja de extensões do Mihon).
Os APKs ficam na release [`ext-v1`](https://github.com/Edward41666/umi-extensoes/releases/tag/ext-v1) e são assinados pela chave `Umi Extensions` (`e0a4872b...a4002`).

## Extensões disponíveis

| Tipo | Extensão | Fonte | Aviso de conteúdo |
|------|----------|-------|-------------------|
| Mangá | **Tao Sect** | taosect.com | Misto |
| Mangá | **Manga Stop** | mangastop.net | Misto |
| Mangá | **OneReader** | onereader.net | Misto |
| Manhwa | **ToonBr** | beta.toonbr.com | Seguro |
| Manhwa | **Tia Manhwa** | tiamanhwa.com | +18 |
| Anime | **Anime Fire** | animefire.plus | Seguro |
| Anime | **Better Anime** | betteranime.net | Seguro |
| Anime | **Animes Digital** | animesdigital.org | Seguro |
| Anime | **Anitube** | www.anitube.vip | Seguro |

## Como adicionar a loja no Umi

1. Abra o Umi.
2. Vá em **Configurações → Navegar**.
3. Na seção **Fontes**, toque em **Repositório de extensões de mangás** (para mangá e manhwa) ou **Repositório de extensões de anime**.
4. Toque em **+** (Adicionar loja de extensões).
5. Cole a URL:
   ```
   https://raw.githubusercontent.com/Edward41666/umi-extensoes/main/index.pb
   ```
6. Confirme. A loja **Umi Extensões** aparece com as extensões disponíveis para instalar.
7. Instale as extensões que quiser; ao abrir a primeira vez o Umi pode pedir confiança na assinatura — aceite (é a chave `Umi Extensions`).

O índice de mangá/manhwa e o de anime são o mesmo arquivo: o Umi filtra pelo tipo de pacote. Adicione a mesma URL nas duas seções se quiser extensões dos dois tipos.

## Observações

- O Umi **não hospeda nenhum conteúdo**. As extensões apenas conectam o app a sites públicos de mangá, manhwa e anime. O conteúdo é de responsabilidade de cada site fonte.
- Extensões de mangá/manhwa compiladas a partir do projeto aberto [keiyoushi/extensions-source](https://github.com/keiyoushi/extensions-source) (Apache-2.0).
- Extensões de anime compiladas a partir do projeto aberto [aniyomiorg/aniyomi-extensions](https://github.com/aniyomiorg/aniyomi-extensions) (Apache-2.0), commit anterior à limpeza de fontes.
- Ícones das extensões: `icons/` neste repositório.
- As fontes podem parar de funcionar se o site mudar; nesse caso é preciso recompilar a extensão (workflow **Build Umi extensions** neste repositório).

## Licença

Apache-2.0 (mesma licença do Umi, Mihon e das extensões originais). Avisos de copyright originais preservados nos projetos fonte.
