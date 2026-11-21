# robos-impressos â€” o corpo do seu robÃ´ de estimaÃ§Ã£o, para imprimir em casa

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![robos-impressos â€” quatro robÃ´s para imprimir em 3D](guia/assets/banner.jpg)](https://inematds.github.io/robos-impressos/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

VocÃª quer montar um robÃ´ simpÃ¡tico em casa e nÃ£o sabe por onde comeÃ§ar: que peÃ§a imprimir, o que comprar, onde vai cada fio. O **robos-impressos** Ã© um conjunto de quatro robÃ´s para imprimir em 3D: um dinossauro e uma capivara de 30 cm, que rodam pelo chÃ£o; um robÃ´ quadrado de mesa, com tela no rosto; e um robÃ´ quadrado de 30 cm, que roda. Cada um tem a sua pasta, com os arquivos jÃ¡ na posiÃ§Ã£o de impressÃ£o, a lista de compras com preÃ§o estimado e link, o guia de impressÃ£o e o esquema de ligaÃ§Ã£o fio a fio. Serve para quem tem acesso a uma impressora 3D com mesa de 256 mm e quer montar, aprender ou ensinar robÃ³tica. Esta Ã© a fase 1: o corpo impresso, montado e ligado. O programa (andar, voz, cÃ¢mera, inteligÃªncia) Ã© a fase 2 e ainda nÃ£o foi feito. E um aviso honesto: Ã© um projeto digital conferido por script. NinguÃ©m imprimiu estas peÃ§as ainda, e a parte elÃ©trica nÃ£o foi testada na bancada.

## ðŸ“– Guia de uso

Guia completo (o que Ã© cada robÃ´, como se move, passo a passo): **https://inematds.github.io/robos-impressos/guia/**

## Os quatro robÃ´s

| Dinossauro | Capivara | RobÃ´ quadrado de mesa | RobÃ´ quadrado que roda |
|---|---|---|---|
| ![dinossauro](projetos/dino/imagens/dino-montado.jpg) | ![capivara](projetos/capivara/imagens/capivara-montado.jpg) | ![robÃ´ quadrado de mesa](projetos/cubo/imagens/cubo-montado.jpg) | ![robÃ´ quadrado que roda](projetos/cubo-rodas/imagens/cubo_rodas-montado.jpg) |
| Roda, vira e inclina a cabeÃ§a, abre a boca e mexe os 2 braÃ§os | Roda, vira e inclina a cabeÃ§a e abre a boca | De mesa: cabeÃ§a com tela de 3,5", gira Â±170Â° e inclina | Roda com 2 motores com encoder; cabeÃ§a com tela de 5", gira Â±170Â° e inclina |
| [projetos/dino/](projetos/dino/README.md) | [projetos/capivara/](projetos/capivara/README.md) | [projetos/cubo/](projetos/cubo/README.md) | [projetos/cubo-rodas/](projetos/cubo-rodas/README.md) |
| [comprar](projetos/dino/LISTA-DE-COMPRAS.md) Â· [imprimir](projetos/dino/IMPRIMIR.md) Â· [ligar](projetos/dino/LIGACAO.md) Â· [plano](projetos/dino/PLANO.md) | [comprar](projetos/capivara/LISTA-DE-COMPRAS.md) Â· [imprimir](projetos/capivara/IMPRIMIR.md) Â· [ligar](projetos/capivara/LIGACAO.md) Â· [plano](projetos/capivara/PLANO.md) | [comprar](projetos/cubo/LISTA-DE-COMPRAS.md) Â· [imprimir](projetos/cubo/IMPRIMIR.md) Â· [ligar](projetos/cubo/LIGACAO.md) Â· [plano](projetos/cubo/PLANO.md) | [comprar](projetos/cubo-rodas/LISTA-DE-COMPRAS.md) Â· [imprimir](projetos/cubo-rodas/IMPRIMIR.md) Â· [ligar](projetos/cubo-rodas/LIGACAO.md) Â· [plano](projetos/cubo-rodas/PLANO.md) |

As imagens e o banner sÃ£o **renders** das peÃ§as do projeto.

<!-- TABELA:resumo -->
| Modelo | Altura (mm) | PeÃ§as | Mesas (impressÃµes) | Filamento total (g)* | ImpressÃ£o total (h)* | RobÃ´ montado (g)* |
|---|---|---|---|---|---|---|
| Dinossauro | 300 | 34 | 12 | 1002 | 40 | 1597 |
| Capivara | 300 | 32 | 11 | 1129 | 44 | 1714 |
| RobÃ´ quadrado | 200 | 15 | 7 | 735 | 28 | 1147 |
| RobÃ´ quadrado que roda | 306 | 19 | 8 | 1143 | 43 | 2214 |

* estimativa por volume, sem fatiador
<!-- /TABELA -->

## O que tem em cada robÃ´

Cada pasta `projetos/<robÃ´>/` (`dino`, `capivara`, `cubo`, `cubo-rodas`) Ã© um projeto completo:

| Arquivo | Para quÃª |
|---|---|
| `README.md` | O que Ã© o robÃ´, a montagem passo a passo, como abrir, a energia e a verificaÃ§Ã£o |
| `LISTA-DE-COMPRAS.md` | O que comprar: quantidade, para que serve, faixa de preÃ§o e link de busca. A fase 2 vem separada |
| `IMPRIMIR.md` | Como imprimir: ordem das mesas, orientaÃ§Ã£o, suporte, paredes e preenchimento de cada peÃ§a |
| `LIGACAO.md` + `ligacao.pt.svg` | Esquema de ligaÃ§Ã£o e tabela fio a fio, com os preparos da bancada |
| `PLANO.md` | As decisÃµes do projeto do robÃ´ e os porquÃªs, a fase 2 e as pendÃªncias |
| `<robÃ´>-stl.zip` | Tudo para imprimir num arquivo sÃ³: STL, 3MF das mesas, programa do Arduino e guias |
| `stl/`, `3mf/`, `mesas/` | Uma peÃ§a por arquivo, jÃ¡ na posiÃ§Ã£o de impressÃ£o, e um 3MF por mesa (peÃ§as juntas por cor) |
| `firmware/` | Programa do Arduino que pÃµe os servos no centro antes da montagem |
| `imagens/` | Renders do modelo: montado, 4 vistas, explodido, esqueleto e mesas |
| `modelo.py`, `montagem.json`, `verificacao.json` | O desenho do robÃ´ em cÃ³digo, o resultado gerado e o resultado dos testes |

Os guias de compra, impressÃ£o e ligaÃ§Ã£o tambÃ©m existem em inglÃªs (`.en.md`) e em espanhol (`.es.md`). O README e o plano de cada robÃ´ estÃ£o sÃ³ em portuguÃªs.

## O que Ã© comum aos quatro

A pasta [`comum/`](comum/README.md) guarda o que os robÃ´s dividem:

- **O cÃ³digo** (`comum/cad/`): todas as medidas num arquivo sÃ³ (`parametros.py`), a biblioteca de formas, o gerador das peÃ§as e o verificador.
- **As peÃ§as iguais** (`comum/pecas/`): o cupom de teste (dos 4 robÃ´s) e, nos dois bichos, o garfo do pescoÃ§o, o berÃ§o do tilt e a capa da esfera.
- **As mesmas regras**: cabe na mesa de 256 mm, parede de 2 mm ou mais, sem suporte sempre que dÃ¡, parafusos sÃ³ por baixo, por trÃ¡s ou por dentro.
- **A mesma eletrÃ´nica de base**: Raspberry Pi, Arduino Uno com Sensor Shield, servos MG996R, baterias 18650 com placa de proteÃ§Ã£o e carga por USB-C.

As decisÃµes que valem para todos, a tabela de semelhanÃ§a com as referÃªncias e o resumo da imprimibilidade estÃ£o em [PLANO.md](PLANO.md).

## O processo, do inÃ­cio ao fim

Legenda: ðŸ§  vocÃª Â· âš™ï¸ comando/script Â· ðŸ¤– `claude -p`

**Para fazer um robÃ´** (nÃ£o precisa instalar nada):

| # | Passo | Comando ou arquivo | Quem |
|---|---|---|---|
| 1 | Escolher o robÃ´ e ler o resumo | `projetos/<robÃ´>/README.md` | ðŸ§  |
| 2 | Baixar os arquivos | `projetos/<robÃ´>/<robÃ´>-stl.zip` (ou `git clone https://github.com/inematds/robos-impressos.git`) | ðŸ§  |
| 3 | Ler os riscos e comprar as peÃ§as | `projetos/<robÃ´>/LISTA-DE-COMPRAS.md` | ðŸ§  |
| 4 | Imprimir o cupom de teste e conferir insertos, parafusos e servo | `comum/pecas/stl/comum-teste-encaixe.stl` no fatiador | ðŸ§  |
| 5 | Medir os componentes marcados **NC** | paquÃ­metro; se a medida nÃ£o bater, passo 9 | ðŸ§  |
| 6 | Imprimir as mesas na ordem sugerida | `projetos/<robÃ´>/IMPRIMIR.md` e `projetos/<robÃ´>/mesas/*.3mf` | ðŸ§  |
| 7 | Fazer os preparos da bancada: energia, servos no centro, cabos, cartÃ£o do Raspberry Pi | `projetos/<robÃ´>/LIGACAO.md` e `projetos/<robÃ´>/firmware/` | ðŸ§  |
| 8 | Assentar os insertos e montar | `projetos/<robÃ´>/README.md â€º Montagem` | ðŸ§  |

**Para mudar o projeto** (medida, peÃ§a ou texto):

| # | Passo | Comando | Quem |
|---|---|---|---|
| 9 | Criar o ambiente Python 3.12+ | `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` | âš™ï¸ |
| 10 | Mudar a medida ou o desenho | editar `comum/cad/parametros.py` ou `projetos/<robÃ´>/modelo.py` | ðŸ§  |
| 11 | Gerar as peÃ§as | `.venv/bin/python comum/cad/gerar.py <id\|todos>` (id: `dino`, `capivara`, `cubo`, `cubo_rodas`) | âš™ï¸ |
| 12 | Verificar: tem de terminar em "TUDO PASSOU" | `.venv/bin/python comum/cad/verificar.py <id\|todos>` | âš™ï¸ |
| 13 | Refazer as imagens (precisa do Blender) | `comum/cad/renders.sh <id>` | âš™ï¸ |
| 14 | Refazer as tabelas dos documentos da raiz | `.venv/bin/python comum/cad/tabelas.py --docs` | âš™ï¸ |
| 15 | Refazer os documentos do robÃ´ em portuguÃªs | `.venv/bin/python guia/src/pagina_robo.py docs <robÃ´> pt` | âš™ï¸ |
| 16 | Traduzir para inglÃªs e espanhol (sÃ³ o que mudou) | `.venv/bin/python guia/src/pagina_robo.py traduzir <robÃ´>` | âš™ï¸ |
| 17 | Refazer os documentos traduzidos, o esquema e o zip | `.venv/bin/python guia/src/pagina_robo.py docs <robÃ´>`, depois `esquema <robÃ´>` e `zip <robÃ´>` | âš™ï¸ |
| 18 | Refazer o guia inteiro (pÃ¡gina de entrada, pÃ¡gina de cada robÃ´ e pÃ¡gina de evoluÃ§Ã£o do desenho) e conferir todas as pÃ¡ginas | `.venv/bin/python guia/src/tudo.py` | âš™ï¸ |
| 19 | Ou refazer sÃ³ a pÃ¡gina de um robÃ´ e conferir links, idiomas e zip | `.venv/bin/python guia/src/pagina_robo.py pagina <robÃ´>` â†’ `conferir <robÃ´>` | âš™ï¸ |
| 20 | Traduzir este README | `.venv/bin/python guia/src/traduzir_readme.py && .venv/bin/python comum/cad/tabelas.py --docs` | âš™ï¸ |
| 21 | Publicar | `git add`, `git commit` e `git push` (GitHub Pages) | ðŸ§  |

Nos passos 15 a 19, `<robÃ´>` Ã© o nome da pasta: `dino`, `capivara`, `cubo` ou `cubo-rodas`. A traduÃ§Ã£o usa o comando
`inema-traduz`, que Ã© da mÃ¡quina de quem mantÃ©m o projeto. Nenhum passo usa `claude -p` hoje.

## Estado

VersÃ£o **v1.1.2**. Os quatro robÃ´s passam nos 11 testes do verificador: malha fechada, cabe na mesa, parede, interferÃªncia, peÃ§a solta, equilÃ­brio, caminho de montagem e imprimibilidade. **Nada foi impresso nem montado, e a parte elÃ©trica nÃ£o foi testada na bancada**: folgas, medidas sem fonte (marcadas NC), preÃ§os e tempos de impressÃ£o sÃ£o pontos de partida. A fase 2 (programa, voz, visÃ£o, navegaÃ§Ã£o, IA) nÃ£o foi comeÃ§ada; as peÃ§as jÃ¡ tÃªm o lugar da cÃ¢mera e dos sensores.

---

Feito por [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>