# Umi — Extensões de Conteúdo

Loja de extensões em português para o aplicativo **Umi** (fork open-source do Animetail/Mihon/Tachiyomi).

**URLs dos índices (protótipo `.pb`, um para cada tipo de loja no Umi):**

- Mangá/manhwa (`NetworkExtensionStore`):
  ```
  https://raw.githubusercontent.com/Edward41666/umi-extensoes/main/index.pb
  ```
- Anime (`NetworkAnimeExtensionStore` — formato diferente, fontes no campo 9):
  ```
  https://raw.githubusercontent.com/Edward41666/umi-extensoes/main/index-anime.pb
  ```

São dois arquivos porque o Umi usa modelos protobuf diferentes para loja de mangá e loja de anime.
Os APKs ficam na release [`ext-v1`](https://github.com/Edward41666/umi-extensoes/releases/tag/ext-v1) e são assinados pela chave `Umi Extensions` (`e0a4872b...a4002`).

**Comunidade:** [Discord do Umi](https://discord.gg/sxQujgCyrq)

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
3. Na seção **Fontes**:
   - **Repositório de extensões de mangás** → toque em **+** e cole `https://raw.githubusercontent.com/Edward41666/umi-extensoes/main/index.pb`
   - **Repositório de extensões de anime** → toque em **+** e cole `https://raw.githubusercontent.com/Edward41666/umi-extensoes/main/index-anime.pb`
4. Confirme. A loja **Umi Extensões** aparece com as extensões disponíveis para instalar.
5. Instale as extensões que quiser; ao abrir a primeira vez o Umi pode pedir confiança na assinatura — aceite (é a chave `Umi Extensions`).

Use o arquivo certo em cada seção: `index.pb` na loja de mangá e `index-anime.pb` na loja de anime. Trocar os dois dá erro de decodificação.

## Observações

- O Umi **não hospeda nenhum conteúdo**. As extensões apenas conectam o app a sites públicos de mangá, manhwa e anime. O conteúdo é de responsabilidade de cada site fonte.
- Extensões de mangá/manhwa compiladas a partir do projeto aberto [keiyoushi/extensions-source](https://github.com/keiyoushi/extensions-source) (Apache-2.0).
- Extensões de anime compiladas a partir do projeto aberto [aniyomiorg/aniyomi-extensions](https://github.com/aniyomiorg/aniyomi-extensions) (Apache-2.0), commit anterior à limpeza de fontes.
- Ícones das extensões: `icons/` neste repositório.
- As fontes podem parar de funcionar se o site mudar; nesse caso é preciso recompilar a extensão (workflow **Build Umi extensions** neste repositório).

## Licença

Apache-2.0 (mesma licença do Umi, Mihon e das extensões originais). Avisos de copyright originais preservados nos projetos fonte.
