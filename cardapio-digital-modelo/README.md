# Modelo de Cardápio Digital

Protótipo demonstrativo feito com HTML, CSS e JavaScript puro. Layout responsivo com identidade visual preta, branca e dourada.

## Arquivos
- `index.html`: estrutura da página.
- `style.css`: visual e adaptação para celular.
- `script.js`: produtos, categorias, carrinho e integração com WhatsApp.

## Personalizar para outro restaurante
Abra `script.js` e edite o objeto `RESTAURANT`:
- `name`: nome que aparece no site.
- `whatsapp`: número oficial no formato internacional, apenas números (55 + DDD + telefone).

Depois, edite a lista `PRODUCTS` com nomes, categorias, preços, descrições e fotos. Os IDs dos produtos devem ser únicos. Use endereços de imagens que permitam acesso público.

**Atenção:** o número atual é um placeholder e o botão de finalização não abre conversa até que um WhatsApp válido seja configurado.

## Publicar
Este projeto pode ser publicado como site estático no GitHub Pages ou Netlify. Para publicar somente esta pasta no Netlify, selecione a pasta `cardapio-digital-modelo` como diretório de publicação.

## Observações
- Os nomes, pratos, preços e restaurante são fictícios.
- Confirme direitos de uso das fotos e substitua por imagens autorizadas pelo estabelecimento antes de usar comercialmente.
- O pedido é enviado como mensagem pré-preenchida para o WhatsApp; não há pagamento online nem gestão de pedidos.
