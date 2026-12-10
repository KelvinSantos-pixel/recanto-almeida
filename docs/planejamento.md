# Recanto Almeida · planejamento (planejar-e-publicar)

## 1. Produto
- Para quem: famílias, grupos de igreja, amigos e casais de BH e região (Contagem, Itaúna, Divinópolis) que querem alugar um sítio inteiro por fim de semana ou feriado.
- O que faz: mostra o sítio (fotos reais), tira dúvidas e leva para o WhatsApp com a consulta de data pronta.
- Fica de fora: preço, calendário em tempo real, pagamento, reserva online, avaliações (não temos nenhuma confirmada).

## 2. Técnico
- Um `index.html` (HTML + CSS + JS puro), fotos em `img/` (webp), fontes hospedadas em `fonts/`.
- Sem banco, sem servidor, sem serviço pago. Hospedagem: a decidir com o Kelvin (GitHub Pages como o site da Val, ou trocar o Netlify atual do cliente).

## 3. Fluxo
- Botões "Consultar data" → rolam até o formulário. Botões de WhatsApp → abrem `wa.me/5531993126532` com mensagem pronta.
- Formulário: nome, entrada, saída, flexível, pessoas, crianças, motivo, piscina aquecida, observação → valida → abre o WhatsApp com tudo escrito.
- Erros: data passada, saída antes da entrada, mais de 30 pessoas, Réveillon 30/12–03/01 já reservado → mensagem embaixo do campo, nada é enviado.

## 4. Design
- Receita `site-clinica-premium`, com as cores da marca: terracota `#ac3a22` (escuro `#8e2e1a`), creme `#f8f0e4`, dourado `#ffc65a`/`#d9a441`, verde-folha do logo `#2f5d3a`, tinta `#3a1f17`.
- Fraunces (títulos) + Figtree (texto). Cantos grandes, vidro fosco, foto no arco, vitrine que corre, títulos com máscara, contato em cortina, barra fixa no celular.

## 5. Dados
- O site não guarda nada. O formulário só monta o texto; quem envia é a pessoa, pelo WhatsApp dela.
- Sem cookies, sem Analytics, sem rastreador.

## 6. Plano
1. Montar o site com fotos e textos reais → conferir no navegador.
2. Rodar `conferir_site.py` (6 larguras) → corrigir.
3. Mostrar ao Kelvin → ajustes.
4. 17 verificações + aprovação → publicar (só com o "sim").
