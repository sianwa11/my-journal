# 📖 My Journal

> A secure, single-user personal journaling application built with Go

**My Journal** is a minimalist web application designed for private reflection and daily thoughts. Built with security and simplicity in mind, it ensures your personal entries remain truly personal with a single-user architecture and robust authentication.

## Motivation

I've always believed in the power of journaling, but I was frustrated with existing solutions. Most journaling apps are either:
- **Too complex** - Loaded with features I don't need
- **Not private enough** - Multi-user systems with potential data exposure  
- **Cloud-dependent** - Requiring subscriptions and trusting third parties with my thoughts
- **Resource heavy** - Bloated with unnecessary frameworks and dependencies

I wanted something **simple, fast, and completely private**. A place where I could write without distractions, knowing my thoughts would never be shared, analyzed, or monetized. 

So I built **My Journal** - a single-user system that runs anywhere, loads instantly, and keeps your entries truly yours. No accounts to manage, no data to leak, no subscriptions to pay. Just you, your thoughts, and a clean writing experience.

## Quick Start

Get up and running in under 5 minutes:

```bash
# 1. Clone and navigate
git clone https://github.com/sianwa11/my-journal.git
cd my-journal

# 2. Install dependencies
go mod download && npm install

# 3. Set up environment
echo "DATABASE_URL=./data/my-journal.db" > .env
echo "JWT_SECRET=your-super-secret-key" >> .env

# 4. Initialize database
go install github.com/pressly/goose/v3/cmd/goose@latest
./scripts/migrateup.sh

# 5. Build and run
npx tailwindcss -i ./static/css/input.css -o ./static/css/output.css
go run main.go
```

**🎉 That's it!** Open [http://localhost:8080](http://localhost:8080) and start journaling.

## Usage

### First Time Setup

1. **Create Account**: Navigate to the app and create your single user account
2. **Login**: Use your credentials to access your journal
3. **Start Writing**: Begin creating your personal journal entries

### Creating Entries

- Click **"New Entry"** to start writing
- Add a **title** and write your thoughts
- **Save** your entry when finished
- **Edit** or **delete** entries anytime

### Managing Your Journal

- **View All Entries**: Browse your journal history on the dashboard
- **Search**: Find specific entries by title or content
- **Export**: Download your entries for backup
- **Security**: Logout when finished to keep your thoughts secure

### API Usage

If you prefer programmatic access:

```bash
# Create user (first time only)
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"yourname","password":"yourpassword"}'

# Login to get JWT token
curl -X POST http://localhost:8080/api/login \
  -H "Content-Type: application/json" \
  -d '{"name":"yourname","password":"yourpassword"}'

# Create a journal entry
curl -X POST http://localhost:8080/api/entries \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"title":"My Day","content":"Today was amazing..."}'

# Get all entries
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  http://localhost:8080/api/entries
```

### Production Deployment

#### Docker Deployment
```bash
# Build production assets
./scripts/buildprod.sh

# Create Docker image
docker build -t my-journal .

# Run container
docker run -p 8080:8080 \
  -e DATABASE_URL="your-database-url" \
  -e JWT_SECRET="your-jwt-secret" \
  my-journal
```

#### Google Cloud Run
```bash
# Configure GitHub Secrets: GCP_CREDENTIALS, DB_URL
# Push to main branch for automated deployment
git push origin main
```

## Contributing

We welcome contributions! Here's how to get started:

### Getting Started

1. **Fork** the repository
2. **Clone** your fork locally
3. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
4. **Set up** your development environment (see Quick Start)

### Development Guidelines

- **Code Style**: Follow Go best practices and run `go fmt`
- **Testing**: Add tests for new features
- **Documentation**: Update README and code comments
- **Commits**: Write clear, descriptive commit messages

### Types of Contributions

- 🐛 **Bug fixes**
- ✨ **New features**
- 📚 **Documentation improvements**
- 🎨 **UI/UX enhancements**
- 🔧 **Performance optimizations**

### Submitting Changes

1. **Test** your changes locally
2. **Commit** your changes (`git commit -m 'Add amazing feature'`)
3. **Push** to your branch (`git push origin feature/amazing-feature`)
4. **Open** a Pull Request with a clear description

### Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/my-journal.git
cd my-journal

# Add upstream remote
git remote add upstream https://github.com/sianwa11/my-journal.git

# Install dependencies
go mod download && npm install

# Set up environment
echo "DATABASE_URL=./data/my-journal.db" > .env
echo "JWT_SECRET=dev-secret-key" >> .env

# Run migrations
./scripts/migrateup.sh

# Start development server
go run main.go
```

### Code Review Process

1. All submissions require review
2. We may suggest changes or improvements
3. Once approved, your PR will be merged
4. Your contribution will be credited

---

## 💻 Tech Stack

| Component | Technology |
|-----------|------------|
| **Backend** | Go 1.24+ |
| **Database** | SQLite / Turso (libSQL) |
| **Frontend** | HTML Templates + Tailwind CSS |
| **Auth** | JWT + bcrypt |
| **Deployment** | Docker + Google Cloud Run |
| **Migrations** | Goose |

---

## 🔌 API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/users` | Create user (only if none exist) |
| `POST` | `/api/login` | Authenticate user |
| `GET` | `/api/entries` | List journal entries |
| `POST` | `/api/entries` | Create new entry |
| `PUT` | `/api/entries/{id}` | Update entry |
| `DELETE` | `/api/entries/{id}` | Delete entry |

---

## 📁 Project Structure

```
my-journal/
├── 🔧 internal/
│   ├── api/           # HTTP handlers & routes
│   ├── auth/          # Authentication logic
│   ├── database/      # DB models & queries
│   └── sql/           # Migration files
├── 🎨 static/         # CSS & static assets
├── 📄 template/       # HTML templates
├── 🛠️ scripts/        # Build & deployment scripts
├── ⚙️ .github/workflows/ # CI/CD configuration
└── 🚀 main.go         # Application entry point
```

---

## 🔒 Security Features

- 🔐 **Password Security**: bcrypt hashing with salt
- 🎫 **Session Management**: JWT-based authentication
- 👤 **Single-User Protection**: Prevents unauthorized account creation
- 🌐 **HTTPS Ready**: TLS support for production deployments

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🆘 Support

Having issues? We're here to help!

- 🐛 **Bug Reports**: [Open an issue](https://github.com/sianwa11/my-journal/issues)

---

<div align="center">

**Built with ❤️ by [sianwa11](https://github.com/sianwa11)**

⭐ **Star this repo if you found it helpful!**

</div>