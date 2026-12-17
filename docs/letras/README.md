# Letreiro: sistema de letras em motion

Estúdio no navegador (um único `index.html`, sem instalar nada) para criar telas de letra animada no estilo dos 6 vídeos de referência, e gravar em MP4/WebM.

Abrir: `docs/letras/index.html` (ou pelo GitHub Pages em `/letras/`). Funciona melhor no Chrome ou Edge.

## Engenharia reversa dos 6 vídeos

Todos são 1920×1080, 30 fps, de 12 a 24 s. A estrutura é sempre a mesma:

| Fase | Tempo | O que acontece |
|---|---|---|
| Entrada | 0 a 2,5 s | o texto aparece em cascata |
| Permanência | resto do vídeo | o texto fica parado e só o fundo se move (loop para o telão) |

### Composição
- **Dois níveis de texto:** uma linha de apoio pequena e uma palavra ou linha herói grande.
- **Fontes de famílias contrastantes:** serifa + condensada, serifa fina + pincel, sans pesada + manuscrita.
- A palavra manuscrita costuma **sobrepor** a outra (“Seus” sobre JUÍZOS, “A” sobre ELE A GLÓRIA).

### Por vídeo

| Vídeo | Texto | Fontes (equivalente gratuito) | Entrada | Fundo e acabamento |
|---|---|---|---|---|
| Todos os dias | TODOS OS DIAS / EU ESTOU EM TUAS MÃOS | display serifada (Marcellus) + condensada (League Gothic) | letra por letra (≈50 ms), depois palavra por palavra (≈220 ms), desfoque → nítido | manchas roxas desfocadas, linhas VHS, aberração cromática, vinheta, brilho |
| Levou | E OS MEUS PECADOS / Levou | serifa fina (Cormorant) + pincel (Kaushan Script) | linha de cima começa **curvada** e se endireita letra por letra; “Levou” se escreve da esquerda para a direita, “L” em degradê azul | foto envelhecida com papel rasgado, grão, poeira, tremulação, sépia |
| Luz | TRAZ / LUZ / PARA AS SOMBRAS | sans black (Montserrat) + didone (Playfair Display) | LUZ surge com desfoque e leve escala; palavras laterais em sequência | fluido azul-petróleo; LUZ em degradê metálico dourado/rosé com brilho passando |
| Santo | SANTO / PRA SEMPRE | pincel seco (Permanent Marker), inclinado | letra por letra com desfoque; “PRA” em bege | fumaça azul-acinzentada, vazamento de luz, aberração forte, brilho |
| Ele a glória | ELE A GLÓRIA + “A” manuscrito | sans extra-larga (Archivo Black) + traço manuscrito | o “A” é **desenhado** (traço) enquanto as palavras aparecem | papel bege com fibras, grão leve |
| Seus juízos | Seus / JUÍZOS | sans black (Montserrat) + script fino vermelho (Mrs Saint Delafield) | “Seus” se escreve; JUÍZOS entra com **falha digital** (tremor e separação de cores) | escuro com manchas roxas e vermelhas, VHS, grão dentro do texto |

### Parâmetros medidos
- Opacidade 0 → 100% com **desfoque de 15 a 25 px → 0**, curva de saída suave (ease-out cúbica).
- Cascata: **40 a 60 ms por letra** ou **200 a 300 ms por palavra**; duração de cada peça 0,6 a 1 s.
- A segunda linha começa quando a primeira está ~70% pronta.
- Aberração cromática de 2 a 4 px; grão 10 a 18%; vinheta 50 a 75%.

## Como o sistema reproduz isso

Motor em Canvas 2D, quadro a quadro, com 4 camadas:

1. **Fundo procedural** (manchas de luz, fluido/fumaça por ruído fractal, papel, degradê, cor) ou imagem/vídeo próprio, com zoom lento.
2. **Camadas de texto**: cada uma com fonte, peso, tamanho, cor ou degradê, cor de destaque (`[colchetes]`), posição, espaçamento, largura, inclinação e rotação.
3. **Animação de entrada** por letra, palavra ou linha: desfoque e surgir, curva que endireita, escrita à mão (máscara que revela), contorno e preenche, falha digital, máquina de escrever. Depois: brilho metálico, flutuar ou respirar.
4. **Acabamento**: grão, grão no texto, linhas VHS, aberração cromática, brilho, vinheta, tremulação, poeira e riscos, vazamento de luz, tom de cor, saída com desfoque.

### Saídas
- Vídeo MP4 (H.264) ou WebM, em 16:9, 9:16, 4:5 ou 1:1, 25/30/60 fps.
- Fundo **transparente** (WebM, Chrome/Edge), **verde** (chroma key) ou **preto** (modo tela), para sobrepor no ProPresenter, Holyrics, OBS ou editor.
- PNG do quadro atual.
- **Lote**: cole a música inteira com blocos separados por linha em branco e grave todas as telas no mesmo estilo.
- Projeto em JSON (salvar/abrir) e fonte própria (.ttf/.otf/.woff2).

### Limites conhecidos
- A gravação é em tempo real: a aba precisa ficar visível até terminar.
- As fontes dos originais são comerciais; os estilos usam equivalentes gratuitos do Google Fonts. Carregue a original para ficar idêntico.
- O “A” desenhado usa o contorno da fonte, não um traço de pena real.
