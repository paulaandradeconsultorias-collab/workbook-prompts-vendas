# 🚀 Workbook Interativo - Prompts de Vendas

Aplicativo web interativo para aprender a criar prompts efetivos de vendas.

## 📱 Acesso

**URL do App:** https://[seu-usuario].github.io/workbook-prompts-vendas/

## ✨ Funcionalidades

- ✅ 10 exercícios práticos interativos
- ✅ Verificação automática de respostas
- ✅ Progresso salvo automaticamente
- ✅ Feedback instantâneo
- ✅ Gabaritos integrados
- ✅ Interface moderna e responsiva
- ✅ Funciona offline (PWA)

## 🛠️ Tecnologias

- HTML5
- CSS3 (Vanilla, sem frameworks)
- JavaScript (Vanilla, sem dependências)
- LocalStorage para persistência
- GitHub Pages para hospedagem

## 📦 Como Publicar no GitHub Pages

### Opção 1: Via GitHub Web (Mais Fácil)

1. **Criar repositório:**
   - Acesse https://github.com/new
   - Nome: `workbook-prompts-vendas`
   - Público
   - Clique em "Create repository"

2. **Upload dos arquivos:**
   - Clique em "uploading an existing file"
   - Arraste todos os arquivos desta pasta
   - Commit: "Initial commit"

3. **Ativar GitHub Pages:**
   - Vá em Settings → Pages
   - Source: "Deploy from a branch"
   - Branch: "main" / folder: "/ (root)"
   - Save

4. **Aguardar deploy:**
   - Em ~2 minutos estará no ar
   - URL: https://[seu-usuario].github.io/workbook-prompts-vendas/

### Opção 2: Via Git (Linha de Comando)

```bash
# 1. Inicializar repositório
cd oficina-prompts-vendas
git init

# 2. Adicionar arquivos
git add .
git commit -m "Initial commit: Workbook Interativo"

# 3. Criar repositório no GitHub
# (Faça isso manualmente em github.com/new)

# 4. Conectar e enviar
git remote add origin https://github.com/[seu-usuario]/workbook-prompts-vendas.git
git branch -M main
git push -u origin main

# 5. Ativar GitHub Pages
# Settings → Pages → Source: main → Save
```

## 🎨 Personalização

### Alterar Cores

Edite as variáveis CSS em `index.html`:

```css
:root {
    --primary: #2563EB;    /* Azul principal */
    --secondary: #10B981;  /* Verde */
    --accent: #F59E0B;     /* Laranja */
}
```

### Adicionar Logo

Substitua o emoji no header por:

```html
<img src="logo.png" alt="Logo" style="height: 60px;">
```

### Customizar Domínio

1. Compre domínio (ex: workbook.seusite.com.br)
2. No GitHub: Settings → Pages → Custom domain
3. Configure DNS do domínio:
   - CNAME apontando para: [seu-usuario].github.io

## 📊 Estrutura de Arquivos

```
workbook-prompts-vendas/
├── index.html              # Aplicativo principal
├── manifest.json           # PWA manifest
├── service-worker.js       # Service worker (offline)
├── README.md              # Este arquivo
└── assets/
    ├── icon-192.png       # Ícone PWA 192x192
    └── icon-512.png       # Ícone PWA 512x512
```

## 🔧 Manutenção

### Atualizar Conteúdo

1. Edite `index.html`
2. Commit e push:
   ```bash
   git add .
   git commit -m "Atualização: [descrição]"
   git push
   ```
3. Aguarde ~2 minutos para deploy

### Ver Logs de Deploy

- GitHub → Actions → Último workflow

## 📱 Instalar como App

Usuários podem instalar no celular/desktop:
1. Abrir no navegador
2. Menu → "Adicionar à tela inicial"
3. Funciona offline!

## 🎯 Próximos Passos

- [ ] Completar exercícios 4-10
- [ ] Adicionar modo escuro
- [ ] Exportar respostas em PDF
- [ ] Integrar com Google Analytics
- [ ] Adicionar certificado de conclusão

## 📞 Suporte

Dúvidas? Abra uma issue no GitHub!

## 📄 Licença

MIT License - Uso livre para fins educacionais.

---

**Desenvolvido com ❤️ para líderes comerciais**
