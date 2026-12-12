# Template – Página VSL (vturb)

Página de VSL em um único arquivo (`index.html`), pronta para colar o player do vturb.

## O que tem
- Faixa corrida no topo, selo com foto, headline e subheadline.
- Botão em movimento acima do vídeo ("A aula já começou. Toque no vídeo para ouvir"), que some quando o play começa.
- Card abaixo do vídeo: "Sua aula gratuita está pronta" → "em andamento" → "pausada" / "metade" / "falta pouco", com barra que acompanha o tempo do vídeo no vturb.
- Botão de compra que aparece no tempo do pitch (+ barra fixa no rodapé).
- Pop-up de aviso ao sair da página.
- Modo demonstração para testar sem o vturb.

## Como usar
Procure por `TROCAR` no `index.html`:
1. Textos entre colchetes (nome da especialista, headline, sub, oferta).
2. `foto-especialista.jpg` e `logo.png` na mesma pasta.
3. Apague o bloco "MODO DEMONSTRAÇÃO" e cole o embed do vturb.
4. Ajuste o `CONFIG` no fim do arquivo (`tempoDoPitch`, `curvaDaBarra`, `avisoAoSair`).
5. Troque o link do checkout nos dois botões.
