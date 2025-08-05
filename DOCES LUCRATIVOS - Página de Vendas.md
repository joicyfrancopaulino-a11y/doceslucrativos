# DOCES LUCRATIVOS - Página de Vendas

## 📋 Sobre o Projeto

Esta é uma página de vendas (landing page) completa e profissional para o ebook "DOCES LUCRATIVOS" da autora Joicy Franco. A página foi desenvolvida com foco em conversão, utilizando técnicas de copywriting e gatilhos mentais para maximizar as vendas.

## ✨ Características

### Design e UX
- **Design Responsivo**: Funciona perfeitamente em desktop, tablet e mobile
- **Paleta de Cores**: #484237, #F2EBDF, #F9F6F0 (tons terrosos e acolhedores)
- **Tipografia**: Roboto (legível e moderna)
- **Animações**: Transições suaves e micro-interações
- **Performance**: Otimizado para carregamento rápido

### Funcionalidades
- **Contador Regressivo**: Cria urgência com tempo limitado
- **Contador de Escassez**: Mostra vagas limitadas (47 de 100)
- **Pop-up de Saída**: Captura usuários que tentam sair
- **Formulário de Captura**: Validação completa dos dados
- **Integração Kiwify**: Pronto para processar pagamentos
- **Navegação Suave**: Scroll automático entre seções

### Seções da Página
1. **Hero/Header**: Título principal, mockup do ebook, CTA primário
2. **Problema**: Identifica as dores do público-alvo
3. **Solução**: Apresenta o ebook como solução
4. **Benefícios**: 3 principais benefícios com ícones
5. **Diferenciais**: 5 pontos únicos do produto
6. **Prova Social**: Depoimentos de clientes satisfeitas
7. **Bônus**: Oferta especial limitada
8. **Garantia**: Garantia de 7 dias
9. **Urgência**: Contador regressivo e escassez
10. **Formulário Final**: Captura de dados e compra
11. **Footer**: Informações legais

## 🚀 Como Usar

### 1. Personalização Básica

#### Alterar Informações do Produto
Edite o arquivo `index.html` e modifique:
- Nome da autora (linha 23)
- Título do ebook (linha 45)
- Preço (linhas 67, 68, 289, 295)
- Número de páginas (linha 52)

#### Alterar Cores
No arquivo `styles.css`, modifique as variáveis CSS (linhas 9-17):
```css
:root {
    --primary-color: #484237;    /* Cor principal */
    --secondary-color: #F2EBDF;  /* Cor secundária */
    --background-color: #F9F6F0; /* Cor de fundo */
}
```

#### Substituir Imagens
Substitua as imagens na pasta `assets/images/`:
- `mockup_ebook_1.jpg`: Mockup principal do ebook
- `mulher_empreendedora_*.jpg`: Fotos para depoimentos
- `doces_caseiros_*.jpg`: Imagens de doces
- `icone_*.png`: Ícones dos benefícios

### 2. Integração com Kiwify

No arquivo `script.js`, linha 108, substitua:
```javascript
const kiwifyUrl = `https://kiwify.app/checkout/SEU-PRODUTO-ID?name=${encodeURIComponent(name)}&email=${encodeURIComponent(email)}&phone=${encodeURIComponent(whatsapp)}`;
```

### 3. Configurações Avançadas

#### Contador Regressivo
No arquivo `script.js`, linhas 12-14:
```javascript
const COUNTDOWN_HOURS = 23;
const COUNTDOWN_MINUTES = 45;
const COUNTDOWN_SECONDS = 12;
```

#### Escassez de Vagas
No arquivo `script.js`, linhas 10-11:
```javascript
const INITIAL_SPOTS = 100;
const CURRENT_SPOTS = 47;
```

#### Pop-up de Saída
Para desabilitar, comente a linha 19 em `script.js`:
```javascript
// initializeExitIntent();
```

## 📱 Responsividade

A página é totalmente responsiva e se adapta a:
- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: até 767px

## 🔧 Arquivos do Projeto

```
doces-lucrativos-landing/
├── index.html              # Estrutura HTML principal
├── styles.css              # Estilos CSS
├── script.js               # Funcionalidades JavaScript
├── assets/
│   └── images/             # Imagens do projeto
├── planejamento.md         # Documentação do planejamento
├── wireframe.md            # Wireframe detalhado
├── todo.md                 # Lista de tarefas
└── README.md               # Este arquivo
```

## 🎯 Gatilhos Mentais Utilizados

1. **Escassez**: "Apenas 47 vagas restantes"
2. **Urgência**: Contador regressivo
3. **Prova Social**: Depoimentos reais
4. **Autoridade**: Resultados comprovados
5. **Reciprocidade**: Bônus gratuito
6. **Garantia**: Risco zero

## 📊 Métricas e Otimização

### Para Melhorar Conversão:
- Teste diferentes headlines
- Varie os depoimentos
- Ajuste o tempo do contador
- Teste diferentes CTAs
- Monitore o funil de conversão

### Analytics Recomendados:
- Google Analytics
- Facebook Pixel
- Hotjar (heatmaps)
- Google Tag Manager

## 🔒 Conformidade Legal

A página inclui:
- Política de Privacidade (link no footer)
- Termos de Uso (link no footer)
- Disclaimer sobre resultados
- Informações de contato

## 🚀 Deploy

### Opção 1: Hospedagem Simples
1. Faça upload de todos os arquivos para seu servidor
2. Configure o domínio
3. Teste todas as funcionalidades

### Opção 2: GitHub Pages
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Ative o GitHub Pages
4. Configure domínio customizado (opcional)

### Opção 3: Netlify/Vercel
1. Conecte seu repositório
2. Configure build settings
3. Deploy automático

## 📞 Suporte

Para dúvidas sobre personalização ou problemas técnicos:
- Verifique a documentação
- Teste em diferentes navegadores
- Valide o HTML/CSS
- Monitore o console do navegador

## 📈 Próximos Passos

1. **Configurar Analytics**: Google Analytics, Facebook Pixel
2. **Testes A/B**: Headlines, CTAs, cores
3. **SEO**: Meta tags, structured data
4. **Performance**: Otimizar imagens, minificar CSS/JS
5. **Automação**: Integrar com email marketing

---

**Desenvolvido com foco em conversão e experiência do usuário.**
**Todos os elementos foram pensados para maximizar as vendas do seu ebook.**

