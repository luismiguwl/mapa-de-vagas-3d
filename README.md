# Mapa 3D das vagas

Modelo 3D interativo do estacionamento do condomínio (Torre A – Pitanga e Torre B – Acerola). As 200 vagas foram desenhadas a partir das plantas, cada uma com o seu número e o apartamento a que pertence. O modelo também mostra o edifício-garagem nos dois pavimentos, a portaria e a área de lazer.

**Acesse:** https://luismiguwl.github.io/mapa-de-vagas-3d/

## Como usar

- Busque um apartamento (ex.: `A 808`, `Acerola 1002`) ou uma vaga (`vaga 87`).
- Gire, mova e aproxime o modelo, ou use as vistas prontas: pátio, lazer, portaria, garagem.
- Clique numa vaga, ou num apartamento na grade das torres, para ver os detalhes.
- A tabela traz a relação completa vaga × unidade e copia tudo em CSV.
- O endereço da página guarda a vaga selecionada (ex.: `#vaga-87`), então dá para mandar o link direto da vaga.

## Fontes e precisão

- Posição das vagas: plantas vetoriais de vagas cobertas, semicobertas e descobertas.
- Relação vaga × unidade: lista final de 08/10/2026, com 200 vagas e 200 unidades, sem repetição.
- Lazer, portaria e entorno: implantação do empreendimento, fotos e vídeo de drone, com diferença de cerca de 1 m.
- Volumes das torres e do lazer, alturas e acabamentos são aproximados.

Página estática em HTML com three.js (r128, via CDN), sem etapa de build.
