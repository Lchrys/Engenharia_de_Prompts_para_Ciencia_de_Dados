# Guia das imagens (exercícios 17 a 19)

Arquivo de apoio: **não vai no zip**. Para cada imagem, anote a ferramenta (nome e versão) e a data de uso, e salve com o nome indicado numa pasta `imagens`.

## Exercício 17 — capa de relatório sobre segurança de dados

**Ferramenta escolhida:** gerador de imagens do ChatGPT (registre com esse nome, não como DALL·E). Abra uma **conversa nova para cada versão**, para uma não influenciar a outra.

Nota que vai no documento:

> O DALL·E foi descontinuado pela OpenAI (modelos desligados na API em 12/05/2026 e DALL·E GPT retirado do ChatGPT). Por isso, as imagens foram geradas no recurso de imagens do próprio ChatGPT. Fonte: https://help.openai.com/en/articles/11084440-images-in-chatgpt (consulta em 08/12/2026).

**V1** (`ex17_v1.png`), frase simples:

```
Uma capa de relatório sobre segurança de dados de uma empresa, sem nenhum texto escrito na imagem.
```

**V2** (`ex17_v2.png`), V1 mais meio e estilo:

```
Uma capa de relatório sobre segurança de dados de uma empresa, sem nenhum texto escrito na imagem. Ilustração vetorial em estilo corporativo moderno, com formas planas e traços limpos.
```

**V3** (`ex17_v3.png`), V2 mais composição, iluminação, paleta e proporção:

```
Uma capa de relatório sobre segurança de dados de uma empresa, sem nenhum texto escrito na imagem. Ilustração vetorial em estilo corporativo moderno, com formas planas e traços limpos. Composição: um grande escudo com um cadeado no centro inferior, ligado a servidores por linhas de rede, com o terço superior livre. Iluminação suave vinda do alto à esquerda, com brilho discreto no escudo. Paleta: azul-marinho, ciano e branco, com um único detalhe em laranja. Proporção vertical 2:3.
```

Confira em cada imagem se apareceu alguma letra ou número. Se aparecer, gere de novo e anote o que aconteceu.

## Exercício 18 — xícara de café no Midjourney

O Midjourney costuma exigir assinatura. Não consegui abrir a documentação oficial para conferir a versão atual, então confira os parâmetros na própria ferramenta ou no material da aula.

**P1** (`ex18_p1.png`), sem parâmetros:

```
a cup of fresh coffee on a wooden table, editorial photography
```

**P2** (`ex18_p2.png`), com proporção e estilização:

```
a cup of fresh coffee on a wooden table, editorial photography --ar 4:5 --stylize 250
```

**P3** (`ex18_p3.png`), P2 mais prompt negativo:

```
a cup of fresh coffee on a wooden table, editorial photography --ar 4:5 --stylize 250 --no spoon, coffee beans, hands, text
```

Anote a versão do modelo mostrada pela ferramenta. Gere as três com a mesma versão. O Midjourney entrega várias opções por prompt: escolha com o mesmo critério nas três.

## Exercício 19 — analista de dados no Stable Diffusion

Abra `gerar_stable_diffusion.ipynb` no Colab, escolha **Ambiente de execução > Alterar o tipo > GPU T4** e execute tudo. Ele gera as quatro imagens com a mesma semente, salva os parâmetros em `parametros.csv` e não usa chave de API.

## Tabelas para preencher depois de ver as imagens

**Exercício 17** (a explicação deve ter até 6 linhas)

| Mudança | O que mudou na imagem | Técnica que causou |
|---|---|---|
| V1 para V2 | | meio e estilo |
| V2 para V3 | | composição, iluminação, paleta e proporção |

**Exercício 18** (até 6 linhas)

| Mudança | O que mudou na imagem | Técnica que causou |
|---|---|---|
| P1 para P2 | | proporção (`--ar`) e estilização (`--stylize`) |
| P2 para P3 | | prompt negativo (`--no`) |

**Exercício 19**

| Imagem | O que mudou em relação à base | Efeito observado |
|---|---|---|
| 2 | prompt negativo | |
| 3 | CFG de 7 para 12 | |
| 4 | passos de 30 para 12 | |

Quando as imagens estiverem na pasta, eu olho cada uma, preencho as tabelas e coloco tudo no documento.
