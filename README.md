# Competição Senac – sites de treino

Sites que fiz em HTML, CSS, JavaScript e PHP treinando para a competição do Senac, em fevereiro e março de 2025.

*Practice websites I built while training for the Senac competition (HTML, CSS, JavaScript, PHP).*

| Pasta | Projeto |
|---|---|
| `Projeto1` | **Doces da Vovó**, site de uma doceria fictícia. Meu primeiro site para a competição, feito em 10/02/2025. |
| `Projeto2 FitTech` | **Energia Fitness**, site de academia com planos e formulário de cadastro. |

## Projeto 1 – Doces da Vovó

### Funcionalidades

- Design responsivo para mobile e desktop
- Vitrine de produtos com imagens e descrições
- Integração com WhatsApp para pedidos
- Formulário de contato com validação
- Navegação limpa e intuitiva
- Esquema de cores profissional focado em tons quentes

### Tecnologias utilizadas

- HTML5
- CSS3 (Grid/Flexbox)
- JavaScript
- PHP (processamento de formulário)

### Estrutura do projeto

- `index.html` – página principal com vitrine de produtos
- `contatos.html` – página com formulário de contato
- `styles.css` – todas as regras de estilização
- `script.js` – validação de formulário
- `processar.php` – processamento backend do formulário

## Rodando

Os sites são estáticos, exceto o envio de formulário, que precisa de PHP:

```bash
cd Projeto1
php -S localhost:8000      # abra http://localhost:8000
```

## English

**Project 1 – Doces da Vovó** ("Grandma's Sweets") is a website for a fictional sweet shop: responsive layout, product showcase, WhatsApp ordering, a validated contact form and PHP form handling. **Project 2 – Energia Fitness** is a gym website with membership plans and a sign-up form.

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE.md): livre para usar, estudar e modificar para fins não comerciais. Uso comercial ou venda não é permitido sem autorização.
