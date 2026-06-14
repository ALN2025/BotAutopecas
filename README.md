# Bot Auto Peças - Sistema de Atendimento WhatsApp

## 🚀 INSTALAÇÃO RÁPIDA

### Para Windows:
1. **Extraia** este ZIP em uma pasta (ex: `C:\BotAutoPecas\`)
2. **Execute** `setup-install.js` (duplo clique ou `node scripts/setup-install.js`)
3. **Siga** as instruções do instalador
4. **Execute** `start-bot.bat` para iniciar o bot
5. **Escaneie** o QR Code com o WhatsApp da empresa

### Para Linux/Mac:
```bash
# 1. Extraia o pacote
unzip BotAutoPecas-Usuario-v2.0.zip

# 2. Entre na pasta
cd BotAutoPecas

# 3. Execute o instalador
node scripts/setup-install.js

# 4. Instale dependências (se necessário)
npm install

# 5. Inicie o bot
node index.js
```

---

## 📋 REQUISITOS DO SISTEMA

### Hardware Mínimo:
- ✅ 2GB RAM
- ✅ 500MB espaço em disco
- ✅ Conexão internet estável

### Software Necessário:
- ✅ **Node.js 16+** ([Download](https://nodejs.org/))
- ✅ **MySQL 5.7+** ou MariaDB ([Download](https://dev.mysql.com/))
- ✅ **WhatsApp Business** ou conta regular

### Opcional (Recomendado):
- 📊 **Navicat** ou MySQL Workbench
- ☁️ **Servidor VPS** para acesso remoto
- 🔒 **Backup automático** configurado

---

## 🔧 CONFIGURAÇÃO PASSO A PASSO

### Passo 1: Executar Instalador
```bash
node scripts/setup-install.js
```

O instalador perguntará:
- 🏢 **Nome da sua empresa**
- 📞 **Telefone para contato**
- 💰 **Chave PIX para pagamentos**
- 🕐 **Horário de funcionamento**
- 🗄️ **Configuração do banco de dados**
- 🔒 **Proteção de grupos**
- ☁️ **Conexão com VPS (opcional)**

### Passo 2: Configurar Banco de Dados
1. Instale MySQL em seu servidor
2. Crie um banco para seu bot:
   ```sql
   CREATE DATABASE bot_suaempresa CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
3. Execute o script `database/schema.sql` neste banco
4. Importe seu estoque via Navicat ou phpMyAdmin

### Passo 3: Iniciar o Bot
```bash
# Windows
start-bot.bat

# Linux/Mac
node index.js
```

### Passo 4: Escanear QR Code
1. Abra WhatsApp no celular da empresa
2. Menu → Dispositivos vinculados → Vincular um dispositivo
3. Escaneie o QR Code que aparece no terminal
4. Aguarde sincronização das conversas

---

## 📱 COMO USAR O BOT

### Para Clientes:
Qualquer pessoa que enviar mensagem receberá automaticamente:

```
👋 Olá! Bem-vindo à [Sua Empresa]

Como posso te ajudar?

1. 🔍 Buscar peça (nome, código ou modelo do carro)
2. 📋 Solicitar orçamento de serviço  
3. 💬 Falar com atendente

Digite o número da opção.
```

### Fluxo de Atendimento:
1. **Buscar Peça**: Consulta automática no estoque MySQL
2. **Orçamento**: Envia solicitação para administrador
3. **Atendente**: Encaminha mensagem para atendimento humano

### Para Administradores:
Envie no privado do bot os comandos:

```
#menu      → Painel de controle
#estoque   → Resumo do estoque
#leads     → Últimos atendimentos
#licenca   → Informações da licença
#grupos    → Status dos grupos
#rr        → Reiniciar bot
```

---

## 🗄️ GERENCIAMENTO DE ESTOQUE

### Importar Estoque:
1. Prepare um arquivo CSV ou Excel com colunas:
   ```
   codigo, nome, marca, aplicacao, quantidade, preco
   ```
2. Use Navicat ou phpMyAdmin para importar
3. O bot consulta automaticamente após importação

### Atualizar Estoque:
1. Receba arquivo atualizado do fornecedor
2. Limpe tabela antiga: `TRUNCATE TABLE estoque`
3. Importe novo arquivo
4. **Sem reiniciar o bot** - consultas já usam dados novos

### Consultas Disponíveis:
- Busca por nome da peça
- Busca por código/SKU
- Busca por modelo de carro
- Busca por marca
- Filtro por disponibilidade

---

## 🔒 PROTEÇÃO DE GRUPOS

### Grupos Protegidos:
Quando o bot é adicionado a um grupo, ele automaticamente:
- ✅ Mostra mensagem de boas-vindas com cadeado 🔒
- ✅ Configura regras contra spam
- ✅ Monitora atividade dos membros
- ✅ Emite advertências automáticas
- ✅ Bloqueia temporariamente spammers

### Indicadores Visuais:
- **🔒** Grupo protegido ativo
- **✅** Sistema verificado
- **⚠️** Aviso de limite excedido
- **🚫** Usuário bloqueado

### Configurar Proteção:
Edite `config/bot.config.json`:
```json
"GROUP_PROTECTION": {
  "enabled": true,
  "lock_emoji": "🔒",
  "max_messages_per_minute": 3,
  "welcome_message": "Bem-vindo ao nosso grupo protegido!"
}
```

---

## ☁️ INTEGRAÇÃO COM VPS (OPCIONAL)

### Benefícios:
- 📊 Monitoramento remoto
- 🔄 Sincronização automática
- 💾 Backup de configurações
- 🔐 Controle centralizado de licenças

### Configurar:
1. Durante instalação, informe dados da VPS
2. O bot criará automaticamente:
   - Registro do HWID (identificador único)
   - Configuração de conexão
   - Sincronização periódica

### Arquivo de Configuração:
`config/vps-connection.json`:
```json
{
  "vps_host": "seu-servidor.com",
  "vps_db_name": "scriptcleanbd",
  "auto_sync": true
}
```

---

## ⚙️ MANUTENÇÃO E SOLUÇÃO DE PROBLEMAS

### Problemas Comuns:

#### 1. Bot não inicia
```
✅ Verifique:
• Node.js instalado: node --version
• Dependências: npm install
• Arquivo de configuração: config/bot.config.json
```

#### 2. MySQL offline
```
✅ Verifique:
• MySQL está rodando
• Credenciais corretas em config/bot.config.json
• Firewall permite porta 3306
```

#### 3. WhatsApp desconecta
```
✅ Solução:
• Delete a pasta .wwebjs_auth/
• Reinicie o bot
• Escaneie novo QR Code
```

#### 4. Erro de licença
```
✅ Execute:
node scripts/setup-install.js --repair
```

### Comandos Úteis:
```bash
# Verificar status do sistema
node scripts/check-hwid.js

# Recriar configuração
node scripts/setup-install.js

# Verificar dependências
npm list
```

---

## 📊 PAINEL ADMINISTRATIVO

### Acesso via WhatsApp:
Envie `#menu` para o bot (apenas administradores)

### Funcionalidades:
- 📦 **Resumo de estoque** (quantidade, sem estoque, baixo)
- 📋 **Orçamentos solicitados**
- 🔍 **Histórico de buscas**
- 💬 **Mensagens para atendente**
- 🗄️ **Status do banco de dados**
- 🔐 **Informações da licença**
- 🔒 **Status dos grupos protegidos**
- 🔄 **Reinicialização do bot**

### Relatórios Disponíveis:
- Estoque por categoria
- Peças mais buscadas
- Horários de pico
- Clientes mais ativos
- Conversões (busca → orçamento)

---

## 🔐 SISTEMA DE LICENÇA

### Como Funciona:
1. **HWID Único**: Identificador baseado no hardware
2. **Registro Automático**: Durante instalação
3. **Validação Periódica**: Verificação de integridade
4. **Proteção contra Cópias**: Sistema único por instalação

### Verificar Licença:
```bash
node scripts/check-hwid.js
```

### Renovar/Transferir:
Contate o suporte com:
- HWID do sistema
- Nome da empresa
- Data da instalação

---

## 📞 SUPORTE TÉCNICO

### Canais de Atendimento:
- **WhatsApp**: +55 54 91376-738
- **Email**: suporte@scriptclean.com.br
- **Site**: scriptcleansolutions.com.br

### Informações para Suporte:
1. HWID do sistema
2. Logs da pasta `logs/`
3. Screenshot do erro
4. Versão do Node.js e MySQL

### SLA (Tempo de Resposta):
- **Crítico**: 2 horas (24/7)
- **Alta**: 4 horas (horário comercial)
- **Normal**: 8 horas (horário comercial)

---

## 📁 ESTRUTURA DE ARQUIVOS

```
BotAutoPecas/
├── 📄 index.js                 # Código principal
├── 📄 package.json            # Dependências
├── 🏃 start-bot.bat           # Iniciador Windows
├── 📁 config/
│   ├── 📄 bot.config.json     # Configuração principal
│   └── 📄 vps-connection.json # Conexão VPS (opcional)
├── 📁 database/
│   └── 📄 schema.sql          # Estrutura do banco
├── 📁 lib/
│   ├── 📄 hwid-manager.js     # Gerenciador de licença
│   └── 📄 group-protection.js # Proteção de grupos
├── 📁 scripts/
│   └── 📄 setup-install.js    # Instalador
├── 📁 logs/                   # Logs do sistema
├── 📁 leads/                  # Atendimentos salvos
├── 📁 estoque/                # Arquivos de estoque
└── 📄 README.md               # Este guia
```

---

## 🆘 FAQ - PERGUNTAS FREQUENTES

### ❓ Quantas mensagens por dia o bot suporta?
**✅ Resposta**: Ilimitadas! O bot usa a mesma conexão do WhatsApp Web.

### ❓ Preciso de servidor dedicado?
**✅ Resposta**: Não obrigatório. Pode rodar em PC comum, mas VPS é recomendado para estabilidade.

### ❓ Posso usar em múltiplas lojas?
**✅ Resposta**: Sim, cada loja precisa de instalação separada com banco de dados próprio.

### ❓ Como faço backup?
**✅ Resposta**: Backup automático via VPS ou manualmente copie a pasta `config/` e o banco de dados.

### ❓ O bot funciona 24/7?
**✅ Resposta**: Sim, se rodar em servidor/VPS. Em PC desktop, depende do computador estar ligado.

### ❓ Posso customizar as mensagens?
**✅ Resposta**: Totalmente! Edite `config/bot.config.json` → seção `MESSAGES`.

---

## 🎯 DICAS PARA MELHOR USO

### Para Lojas:
1. **Mantenha estoque atualizado** - importe semanalmente
2. **Configure horários realistas** - evite expectativas fora do horário
3. **Monitore o painel** - acompanhe métricas importantes
4. **Treine a equipe** - todos devem saber usar comandos admin

### Para Performance:
1. **Use VPS** para estabilidade 24/7
2. **Otimize MySQL** com índices nas colunas de busca
3. **Limpe logs antigos** periodicamente
4. **Atualize Node.js** para versões estáveis

### Para Segurança:
1. **Altere senhas padrão** do MySQL
2. **Use firewall** no servidor
3. **Faça backups regulares**
4. **Monitore logs** de violações

---

## 📄 LICENÇA E TERMOS

### Direitos:
- Uso comercial permitido
- Personalização total permitida
- Distribuição para clientes permitida

### Restrições:
- ⛔ Revenda do código fonte
- ⛔ Engenharia reversa
- ⛔ Remoção de créditos

### Suporte Incluído:
- 6 meses de suporte técnico
- Atualizações de segurança
- Correção de bugs críticos

### Contato Comercial:
**ScriptClean Solutions**  
📧 contato@scriptclean.com.br  
📞 +55 54 91376-738  
🌐 scriptcleansolutions.com.br

---

**Última atualização**: Junho 2026  
**Versão**: 2.0  
**ScriptClean Solutions** - Transformando atendimento automotivo! 🚗💨
