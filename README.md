# 💇 BeautyScheduler - Sistema de Agendamento para Salão de Beleza

<div align="center">
  <img src="https://img.shields.io/badge/Django-5.1.5-092E20?style=for-the-badge&logo=django&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge"/>
</div>

## 📋 Sobre o Projeto

**BeautyScheduler** é uma aplicação web desenvolvida em **Django** para um salão de beleza. Funciona como uma landing page completa para apresentar os profissionais, serviços e portfólio do salão, com integração direta ao **WhatsApp** para agendamento de horários.

O sistema conta com uma interface administrativa (Django Admin) que permite gerenciar todo o conteúdo de forma dinâmica — sem precisar alterar código para atualizar informações.

> **Status:** Em desenvolvimento
> **Idioma:** Português (Brasil)

---

## ✨ Funcionalidades

### 🌐 Página Única (Single Page)
- **Header / Hero** — Banner de boas-vindas com imagem de fundo e chamada principal
- **Sobre** — Seção institucional com descrição do salão
- **Serviços** — Grid com todos os serviços oferecidos, fotos, descrições e botão de agendamento via WhatsApp
- **Galeria** — Portfólio visual com fotos de trabalhos realizados (efeito grayscale no hover)
- **Profissionais** — Cards com foto, nome e especialidade de cada profissional
- **Contato / Footer** — Endereço, telefone, e-mail, WhatsApp, formulário de contato e redes sociais

### 🔧 Painel Administrativo
- CRUD completo de **Profissionais**
- CRUD completo de **Serviços** (vinculados a profissionais)
- CRUD completo da **Galeria** de fotos

### 📱 Integrações
- **WhatsApp** — Agendamento direto via link `wa.me` personalizado por profissional
- **Formspree** — Formulário de contato com envio por e-mail
- **Redes Sociais** — Links para Facebook, Instagram e Twitter

### 🎨 Design
- **Responsivo** — Adaptável a dispositivos móveis (5 breakpoints)
- **Animações** — Scroll animations com AOS (Animate On Scroll)
- **Tipografia personalizada** — Google Fonts (Montserrat, Bebas Neue, Bona Nova SC, Poppins)

---

## 🛠️ Tecnologias Utilizadas

### Backend
| Tecnologia | Versão | Função |
|------------|--------|--------|
| [Django](https://www.djangoproject.com/) | 5.1.5 | Framework web |
| [Pillow](https://python-pillow.org/) | 11.1.0 | Processamento de imagens |
| [SQLite](https://www.sqlite.org/) | — | Banco de dados (desenvolvimento) |
| PostgreSQL | — | Banco de dados (configurado para produção) |
| Python | 3.x | Linguagem de programação |

### Frontend
| Tecnologia | Versão | Função |
|------------|--------|--------|
| [Bootstrap](https://getbootstrap.com/) | 5.3 | Framework CSS |
| [Font Awesome](https://fontawesome.com/) | 6 | Biblioteca de ícones |
| [AOS](https://michalsnik.github.io/aos/) | 2.3.4 | Animações ao scroll |
| [Google Fonts](https://fonts.google.com/) | — | Fontes personalizadas |

### Serviços Externos
- **WhatsApp API** (`wa.me`) — Links diretos para agendamento
- **Formspree** — Backend para formulário de contato

---

## 🗃️ Modelos de Dados

### Profissional
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `nome` | CharField(100) | Nome do profissional |
| `especialidade` | CharField(100) | Especialidade (ex: Cabelereira) |
| `descricao` | TextField(255) | Descrição/bio |
| `telefone_whatsapp` | CharField(16) | WhatsApp (único) |
| `foto` | ImageField | Foto de perfil |

### Servico
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `nome` | CharField(100) | Nome do serviço |
| `profissional` | ForeignKey(Profissional) | Profissional responsável |
| `descricao` | TextField(255) | Descrição |
| `horario_inicio` | TimeField | Horário de início |
| `horario_fim` | TimeField | Horário de término |
| `imagem` | ImageField | Imagem ilustrativa |

### Galeria
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `nome` | CharField(100) | Nome/título da imagem |
| `imagem` | ImageField | Arquivo de imagem |

---

## 🚀 Como Executar

### Pré-requisitos
- Python 3.x instalado
- Git (opcional)

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/Gulirovisk/SalaoBeleza.git
cd SalaoBeleza

# 2. Crie e ative um ambiente virtual
python -m venv venv
.\venv\Scripts\Activate.ps1  # Windows
# source venv/bin/activate    # Linux/Mac

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Execute as migrações
python manage.py migrate

# 5. Crie um superusuário (para acessar o admin)
python manage.py createsuperuser

# 6. Inicie o servidor
python manage.py runserver
```

Acesse:
- **Site:** http://127.0.0.1:8000/
- **Admin:** http://127.0.0.1:8000/admin/

### Populando o banco (opcional)

Para adicionar conteúdo rapidamente, acesse o **Django Admin**, faça login com o superusuário criado, e utilize a interface para cadastrar:
1. Profissionais
2. Serviços (vinculando a cada profissional)
3. Imagens na Galeria

---

## 📁 Estrutura do Projeto

```
SalaoBeleza/
│
├── app/                        # Aplicação principal
│   ├── admin.py                # Configuração do admin
│   ├── models.py               # Modelos de dados
│   ├── views.py                # Views (lógica das páginas)
│   ├── urls.py                 # Rotas da aplicação
│   ├── migrations/             # Migrações do banco de dados
│   ├── static/                 # Arquivos estáticos (CSS, imagens, ícones)
│   │   ├── css/styles.css      # Estilos personalizados
│   │   └── icon/               # Ícones e imagens do layout
│   └── templates/
│       └── index.html          # Template da página principal
│
├── config/                     # Configuração do projeto Django
│   ├── settings.py             # Configurações gerais
│   ├── urls.py                 # Rotas raiz
│   ├── wsgi.py                 # Configuração WSGI
│   └── asgi.py                 # Configuração ASGI
│
├── media/                      # Mídias enviadas pelos usuários
│   ├── galerias/               # Fotos da galeria
│   ├── profissionais/          # Fotos dos profissionais
│   └── servicos/               # Imagens dos serviços
│
├── manage.py                   # Gerenciador do Django
├── requirements.txt            # Dependências do projeto
├── db.sqlite3                  # Banco de dados SQLite
└── .gitignore
```

---

## 📸 Capturas de Tela

*(Adicione aqui prints do projeto — home, admin, seções)*

---

## 👨‍💻 Desenvolvedor

**Lucio Garcia**
- GitHub: [@Gulirovisk](https://github.com/Gulirovisk)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
