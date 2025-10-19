# 📖 My Journal

> A secure, single-user personal journaling application built with Go

**My Journal** is a minimalist web application designed for private reflection and daily thoughts. Built with security and simplicity in mind, it ensures your personal entries remain truly personal with a single-user architecture and robust authentication.

## ✨ Why My Journal?

- **🔒 Privacy First**: Single-user system ensures your thoughts stay private
- **🚀 Lightning Fast**: Built with Go for optimal performance
- **🎨 Clean Interface**: Beautiful, distraction-free writing experience
- **☁️ Cloud Ready**: Deploy anywhere with Docker and cloud support
- **📱 Responsive**: Works seamlessly on desktop and mobile

---

## 🚀 Quick Start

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

## 📋 Prerequisites

- **Go** 1.24 or higher
- **Node.js** 18+ (for Tailwind CSS)
- **Docker** (optional, for containerized deployment)
- **Google Cloud CLI** (optional, for cloud deployment)

---

## 🛠️ Development Setup

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/sianwa11/my-journal.git
   cd my-journal
   ```

2. **Install dependencies**
   ```bash
   # Go modules
   go mod download
   
   # Node.js packages for Tailwind
   npm install
   ```

3. **Environment configuration**
   
   Create `.env` file:
   ```env
   DATABASE_URL=./data/my-journal.db
   JWT_SECRET=your-super-secret-jwt-key-here
   PORT=8080
   ```

4. **Database setup**
   ```bash
   # Install migration tool
   go install github.com/pressly/goose/v3/cmd/goose@latest
   
   # Run migrations
   ./scripts/migrateup.sh
   ```

5. **CSS compilation**
   ```bash
   # Development (with watch)
   npx tailwindcss -i ./static/css/input.css -o ./static/css/output.css --watch
   
   # Production build
   npx tailwindcss -i ./static/css/input.css -o ./static/css/output.css --minify
   ```

6. **Start the application**
   ```bash
   go run main.go
   ```

   📱 **Access:** [http://localhost:8080](http://localhost:8080)

---

## 🚀 Production Deployment

### 🐳 Docker Deployment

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

### ☁️ Google Cloud Run

**Automated CI/CD** is configured via GitHub Actions:

1. **Configure GitHub Secrets:**
   - `GCP_CREDENTIALS`: Service account JSON
   - `DB_URL`: Database connection string

2. **Deploy:**
   ```bash
   git push origin main
   ```

3. **Automatic pipeline:**
   - ✅ Build application & CSS
   - ✅ Create & push Docker image
   - ✅ Run database migrations
   - ✅ Deploy to Cloud Run

---

## 🗃️ Database Configuration

### SQLite (Development)
```env
DATABASE_URL=./data/my-journal.db
```

### Turso (Production)
```env
DATABASE_URL=libsql://your-database.turso.io?authToken=your-token
```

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

## 🤝 Contributing

We welcome contributions! Here's how to get started:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Guidelines

- Write clear, descriptive commit messages
- Add tests for new features
- Follow Go best practices and formatting
- Update documentation as needed

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🆘 Support

Having issues? We're here to help!

- 🐛 **Bug Reports**: [Open an issue](https://github.com/sianwa11/my-journal/issues)
- 💡 **Feature Requests**: [Start a discussion](https://github.com/sianwa11/my-journal/discussions)
- 📚 **Documentation**: Check our [Wiki](https://github.com/sianwa11/my-journal/wiki)

---

<div align="center">

**Built with ❤️ by [sianwa11](https://github.com/sianwa11)**

⭐ **Star this repo if you found it helpful!**

</div>