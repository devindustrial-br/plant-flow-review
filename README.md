# plant-flow-review

> Revisão digital de fluxogramas da planta, feita por quem opera a planta.

## O problema
O fluxograma oficial envelhece na parede: equipamento trocado, tag nova,
linha alterada — e o desenho continua o mesmo. O retagueamento se perde em
papel, foto de celular e conversa de corredor.

## A ideia
Um portal mobile, acessado por QR code na área, onde o operador abre a prancha
do seu processo e lança a mudança na hora: equipamento, tag antiga, tag nova,
foto e observação. A engenharia/PCM revisa, aprova e exporta a lista de
mudanças para atualizar o desenho oficial.

## Arquitetura (conceito)
```
QR code na área ──▶ Portal mobile ──▶ Fila de revisão ──▶ Exportação (planilha)
Pranchas por processo        ▲              │
                             └── histórico de mudanças por equipamento
```

## Roadmap
- [ ] Demonstração com planta fictícia
- [ ] Fila de revisão com aprovação
- [ ] Exportação de mudanças

---
*Conceito sanitizado com dados fictícios. Quer algo assim na sua planta? Fale comigo.*
