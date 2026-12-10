# CONTEXTO · Site Recanto Almeida

Sítio de aluguel de temporada em Azurita, Mateus Leme (MG), a ~50 min de BH. Instagram @recanto.almeida.mg.
Feito com a receita `site-clinica-premium` (site da Val) adaptada para hospedagem.

## Repositório
- GitHub `KelvinSantos-pixel/recanto-almeida` (público), ramo `main`. No ar pelo GitHub Pages desde 09/12/2026: https://kelvinsantos-pixel.github.io/recanto-almeida/ (publicado com o "sim" do Kelvin). Todo push na `main` atualiza o site.
- 17 verificações feitas em 09/12/2026: aviso de privacidade no rodapé; sem cookies, rastreadores ou pedidos a outros servidores; fotos e vídeos são do próprio Instagram do sítio; avaliações reais do Google.

## Onde está cada coisa
- `index.html` — site inteiro (CSS e JS dentro). WhatsApp e datas bloqueadas no topo do `<script>` final (`WA`, `BLOQUEIOS`).
- Layout próprio (09/12/2026, pedido do Kelvin: diferente da Val e mais útil pra quem aluga). Só a bolinha e a barra do WhatsApp continuam iguais às da Val.
  - Topo: foto na largura toda + cartão "Consulte sua data" (entrada, saída, pessoas → WhatsApp). Ele preenche também a consulta completa e o calendário.
  - Espaços: grade de fotos (`.bento`) + "O que tem no sítio" (`.amenities`), com a coluna "Pergunte antes" para o que não está confirmado.
  - Eventos (`#eventos`, 09/12/2026): abas Casamento, Batismo e igreja, Aniversário e festa, Família e amigos, Empresa. Cada aba tem foto, lista, "ideia de roteiro" e botão que marca a ocasião na consulta. A ocasião também está na consulta rápida (`#q-oc`) e nos motivos do formulário. Falta o dono confirmar que aceita eventos e batismo na piscina.
  - Painéis interativos (10/12/2026): "Um dia no Recanto" (`.dia`, linha do tempo 7h a 21h com foto e texto) e "Monte sua estadia" (`#planejar`: ocasião, pessoas, noites, piscina/crianças/churrasco → roteiro, dicas, lista do que levar, envio pelo WhatsApp e "Escolher as datas", que preenche a consulta). Nada é guardado no aparelho.
  - Como chegar: botões de rota no Google Maps e Waze; vídeo do pôr do sol no lugar da foto.
  - Consulta: calendário (`#cal`) com as datas de `BLOQUEIOS` riscadas; tocar na entrada e na saída preenche o formulário.
- `img/` — fotos recortadas dos posts do Instagram e do site antigo (sem o texto por cima). `og.jpg` = imagem de compartilhamento.
- `midia/` — vídeos do Instagram: `passeio.mp4` (43 s, com som ao tocar) e `cafezinho.mp4` (pôr do sol em loop, sem som). Ficaram de fora: o vídeo da estrada (câmera de segurança) e os 2 reels de dezembro que dizem "até 25 pessoas" (a bio e o site dizem 30; confirmar).
- `fonts/` — Playfair Display (títulos, a mesma do site da Val, pedido do Kelvin 09/12/2026) e Figtree (texto), do @fontsource-variable. Os arquivos Fraunces ficaram na pasta, sem uso.
- Cores tiradas da logo (09/12/2026): verde-escuro `#1d4a38` (botões, `--barro-deep`), laranja do tucano `#c4520a` (destaques, `--barro`), amarelo do bico `#f7b52c` (`--gold`), tinta `#142526`, creme `#fbf6e8`. Os nomes das variáveis continuam os antigos.
- Frase do topo: "Pra reunir quem você ama, com vista pra serra." (o Kelvin não gostou de "só pro seu grupo").
- `docs/planejamento.md` — os 6 documentos.

## Confirmado (Instagram e site antigo sitiorecantoalmeida.netlify.app)
- Até 30 pessoas; piscina aquecida (pedir com 48h); churrasqueira; cozinha completa (fogão, geladeira, utensílios); sinuca; mesas longas em área coberta; redes; campo com gol, vôlei; mirante com vista; quartos, suíte de casal, dormitório coletivo, banheiros.
- Caminho: saída de BH pelo Anel sentido oeste, MG-050 sentido Itaúna, asfalto quase todo o trajeto.
- WhatsApp 31 99312-6532 (do site antigo deles). Réveillon (30/12 a 03/01) já reservado.
- Google Maps "Sítio Recanto Almeida": 5,0 com 15 avaliações (visto em 09/12/2026), R. Otávio J. Resende, Azurita, Mateus Leme, 35670-000, coordenadas -20.0013473, -44.4902286. No site: 3 avaliações completas (Marcelo B., Rafaela D., Andrea C.) e 3 trechos, com pequenos erros de digitação corrigidos. As outras 12 exigem login no Google.
- Dois WhatsApp (decisão do Kelvin, 09/12/2026): (31) 99312-6532 é o principal (botões e formulário); (31) 99587-5169, o do Google, aparece também no contato.

## Falta confirmar com o cliente
- Horário de entrada e saída, número de quartos e camas, se aceita pet, roupa de cama, regras de som, sinal de celular/Wi-Fi, valores e formas de pagamento.
- Nada disso foi inventado no site; as perguntas frequentes respondem "a gente confirma pelo WhatsApp".

## Não usar
- Número de hóspedes atendidos e "últimas vagas": nada disso está confirmado. Nota e avaliações só as do Google, atualizando quando mudarem.
