# Página — 36 Sobremesas

Abra `index.html` no navegador. A página usa HTML, CSS e JavaScript no mesmo arquivo e imagens reais na pasta `assets`.

## O que configurar

No início do JavaScript em `index.html`, preencha o objeto `CONFIG`:

- `priceLabel`: preço exibido na oferta;
- `priceNote`: observação sobre pagamento e total;
- `checkoutUrl`: link do checkout;
- `guaranteeNote`: texto da garantia, somente se ela for oferecida;
- `orderBumps`: lista de complementos opcionais.

Exemplo de complemento:

```js
{ id: "complemento-1", title: "Nome do complemento", description: "O que a pessoa recebe.", priceLabel: "+ R$ 0,00" }
```

A seção de complementos só aparece quando houver pelo menos um item em `orderBumps`. A seleção visual na página não altera o checkout por si só: os complementos também precisam ser configurados na plataforma de pagamento.

## Observação sobre as imagens

Capa aprovada, índice, páginas e fotos atualizados para o material corrigido aprovado (`36-Sobremesas-Guia-Inteligente.pdf`), com títulos sem marcas. Preço, checkout, garantia e order bumps continuam sem configuração, aguardando definição de Guia.
