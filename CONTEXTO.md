# CONTEXTO · Site Recanto Almeida

Sítio de aluguel de temporada em Azurita, Mateus Leme (MG), a ~50 min de BH. Instagram @recanto.almeida.mg.
Feito com a receita `site-clinica-premium` (site da Val) adaptada para hospedagem.

## Repositório
- GitHub `KelvinSantos-pixel/recanto-almeida` (público), ramo `main`. No ar pelo GitHub Pages desde 09/12/2026: https://kelvinsantos-pixel.github.io/recanto-almeida/ (publicado com o "sim" do Kelvin). Todo push na `main` atualiza o site.
- 17 verificações feitas em 09/12/2026: aviso de privacidade no rodapé; sem cookies, rastreadores ou pedidos a outros servidores; fotos e vídeos são do próprio Instagram do sítio; avaliações reais do Google.

## Onde está cada coisa
- `index.html` — site inteiro (CSS e JS dentro). WhatsApp e datas bloqueadas no topo do `<script>` final (`WA`, `BLOQUEIOS`).
- Layout próprio (09/12/2026, pedido do Kelvin: diferente da Val e mais útil pra quem aluga). Só a bolinha e a barra do WhatsApp continuam iguais às da Val.
  - Ordem (revisão impeccable, 10/12/2026): topo → fotos → passeio → "Um dia no Recanto" → espaços (`#espacos`) → eventos → "Monte sua estadia" (`#planejar`) → consulta (`#consulta`) → avaliações → como chegar → dúvidas → contato. Saíram a grade `.bento`, a frase em destaque e "Como funciona" (o CSS deles ficou, sem uso).
  - Um funil só: consulta rápida do topo → consulta completa (calendário + formulário) → WhatsApp. O planejador não manda mais WhatsApp direto: "Levar meu plano pra consulta" marca ocasião e pessoas e escreve o plano em "Observações".
  - Ocasiões iguais em todo o site: Casamento, Batismo e igreja, Aniversário e festa, Família e amigos, Empresa (+ Outro). Os chips do topo abrem a aba certa em Eventos.
  - Planejador: roteiro próprio para 1 noite, 2 noites e 3+ (`ROT[ocasião][1|2]`); no celular, resumo fixo (`.plan-mini`) some quando o roteiro aparece.
  - "Mandar pro grupo" (10/12/2026, ideia adaptada do site da JFA): botão no planejador que abre o WhatsApp sem número fixo, com o roteiro e o link do site, pra pessoa mandar ao grupo da família ou da igreja.
  - Calendário: datas de `BLOQUEIOS` riscadas, fins de semana em amarelo-claro, resumo "sex → dom · 2 noites", botão "Próximo fim de semana", legenda.
  - Acessibilidade: erros ligados aos campos (`aria-invalid`), botão "Pausar as fotos", movimento reduzido para tudo, link com #âncora abre na seção. Laranja escurecido para `#ad4707` (contraste).
  - Celular (≤600px, 10/12/2026): ocasiões do topo numa linha que desliza, frase das ocasiões some (os botões já dizem), "O que tem no sítio" e avaliações viram cartões que deslizam pro lado com "Arraste", e o depoimento repetido da consulta some. Página caiu de ~16.500 para ~14.800 px.
  - Aconchego (10/12/2026, pedido "mais bonito e aconchegante"; pesquisa em sites de pousada e no Pinterest): o fundo esquenta do creme ao pêssego claro conforme desce (o dia passando; parado em `#f6e1d2` pra manter contraste ≥4,5), grão de papel por cima, botão principal terracota liso, fotos levemente aquecidas, vídeo do passeio em arco, recados escritos à mão em Caveat (`.note`, `fonts/caveat-…woff2`) no passeio, nas avaliações e nos roteiros dos eventos, "O que tem no sítio" sem cartões, com um bilhete preso.
  - Serra em camadas (movimento): no fim do topo, duas cristas (`.ridge-back` se move com `--hp`); antes do contato, `.dusk` com 3 camadas de serra em parallax e o sol que desce e fica alaranjado com a rolagem (`--dk`, calculado no `onScrollFx`). Movimento reduzido: tudo parado.
  - Cuidados que já deram problema (10/12/2026), conferir sempre antes de publicar:
    - Vitrine de fotos: `touch-action:pan-x pan-y` (com `pan-y` o dedo não arrastava no celular). Dedo na tela para a vitrine; ela volta a correr 2,5 s depois de soltar.
    - Vídeos do Instagram são verticais (9:16) e têm frases gravadas: a moldura do passeio é 9:16 (nada cortado); o cafezinho fica alinhado pelo topo.
    - Sem buracos em branco: blocos `[data-reveal]` nunca ficam invisíveis (só sobem de leve); espaço entre seções 48–76 px (44 px no celular).
  - Fica pro dono confirmar: eventos, batismo na piscina, roupa de cama, carvão, 25 ou 30 pessoas.
- `img/` — fotos recortadas dos posts do Instagram e do site antigo (sem o texto por cima). `og.jpg` = imagem de compartilhamento.
- `midia/` — vídeos do Instagram: `passeio.mp4` (43 s, com som ao tocar) e `cafezinho.mp4` (pôr do sol em loop, sem som). Ficaram de fora: o vídeo da estrada (câmera de segurança) e os 2 reels de dezembro que dizem "até 25 pessoas" (a bio e o site dizem 30; confirmar).
- `fonts/` — Playfair Display (títulos, a mesma do site da Val, pedido do Kelvin 09/12/2026), Figtree (texto) e Caveat (recados à mão, OFL), do @fontsource-variable. Os arquivos Fraunces ficaram na pasta, sem uso.
- Cores tiradas da logo (09/12/2026): verde-escuro `#1d4a38` (botões, `--barro-deep`), laranja do tucano `#ad4707` (era #c4520a) (destaques, `--barro`), amarelo do bico `#f7b52c` (`--gold`), tinta `#142526`, creme `#fbf6e8`. Os nomes das variáveis continuam os antigos.
- Frase do topo: "Pra reunir quem você ama, com vista pra serra." (o Kelvin não gostou de "só pro seu grupo").
- Casamento (10/12/2026, pedido do Kelvin): nunca escrever "mini casamento" nem palavras que diminuam o sonho (pequeno, simples). Tom: o grande dia, o sonho do casal, a serra de cenário.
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
