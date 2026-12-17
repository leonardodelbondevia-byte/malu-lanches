# Malu Lanches 🍔

Site de cardápio e pedidos da **Malu Lanches**: hambúrgueres, cachorro-quente, combos, bebidas e açaí.
O cliente monta o pedido na página e envia pronto pelo WhatsApp.

🔗 **Acesse:** https://leonardodelbondevia-byte.github.io/malu-lanches/

## Funcionalidades

- Cardápio completo por categorias: lanches (carne normal ou picanha), especiais, cachorro-quente, combos e porções, açaí e bebidas
- Carrinho com quantidade de cada item e total calculado na hora
- Formulário de pedido com nome, entrega ou retirada, endereço, forma de pagamento (com troco) e observações
- Envio do pedido formatado direto para o WhatsApp da loja
- Botão flutuante de WhatsApp e link para o Instagram
- Layout responsivo, pensado primeiro para celular
- Acessível: navegação por teclado e respeito à opção de reduzir animações

## Tecnologias

- HTML, CSS e JavaScript puro, num único arquivo (`index.html`)
- Sem servidor, banco de dados ou dependências
- Hospedagem gratuita no GitHub Pages
- Pedidos pelo link `wa.me` do WhatsApp (sem custo e sem API)

## Como atualizar o cardápio

Toda a configuração fica no início do `<script>` do `index.html`, no bloco marcado como **CONFIGURAÇÃO**:

- `WA`: número do WhatsApp (DDI + DDD + número, só dígitos)
- `MENU`: categorias, itens, descrições e preços
- `COMPLEMENTOS`: lista de complementos do açaí

Exemplo de item com duas opções de preço:

```js
{n:"X-Tudo", d:"Pão, carne, queijo, presunto, ovo, calabresa, bacon, salada e molho.", p:[["Normal",17],["Picanha",20]]}
```

Para mudar um preço, troque o número e salve. O GitHub Pages atualiza o site em 1 ou 2 minutos.

## Segurança

O site é estático: não coleta nem armazena dados. As informações do pedido só são montadas na mensagem que o próprio cliente envia pelo WhatsApp.
O total da mensagem serve de referência, e os valores devem ser conferidos pela loja antes de confirmar o pedido.

## Autor

Desenvolvido por **Leonardo Gomes** · [LinkedIn](https://www.linkedin.com/in/leonardo-wendel-delbon-gozzi-gomes) · [Portfólio](https://leonardodelbondevia-byte.github.io/portfolio-automacao/)
