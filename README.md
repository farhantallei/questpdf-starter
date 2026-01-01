# QuestPDF Starter – .NET PDF Generation Boilerplate

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=flat&logo=dotnet&logoColor=white)
![QuestPDF](https://img.shields.io/badge/QuestPDF-2024.12-FF6B6B?style=flat&logo=adobe-acrobat-reader&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat&logo=docker&logoColor=white)
![C#](https://img.shields.io/badge/C%23-13-239120?style=flat&logo=csharp&logoColor=white)

A modern **.NET boilerplate** focused on **QuestPDF** for professional PDF generation. This project is designed for speed, maintainability, and production-ready PDF generation with Docker support, testing, logging, and health checks preconfigured.

---

## ✨ Features

- ⚡ **.NET 9.0** (Latest LTS)
- 📄 **QuestPDF 2024.12** (Professional PDF generation)
- 🐳 **Docker Ready** (Multi-stage build)
- 🧪 **Testing setup** with xUnit + FluentAssertions
- 🩺 **Health check endpoint**
- 📝 **Structured logging** with Serilog
- 🧹 **EditorConfig** for code style
- 🛠 Fully **C# 13** ready
- 🔒 **License management** for QuestPDF

---

## 🧰 Tech Stack

| Category | Technology |
|--------|------------|
| Runtime | .NET 9.0 |
| PDF Engine | QuestPDF 2024.12 |
| Web Framework | ASP.NET Core Minimal API |
| Testing | xUnit, FluentAssertions |
| Logging | Serilog |
| Containerization | Docker (Alpine-based) |
| Language | C# 13 |

---

## 🚀 Getting Started

### Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Docker](https://www.docker.com/) (optional, for containerization)

### Install dependencies

```bash
dotnet restore
```

### Start development server

```bash
dotnet run --project src/QuestPdfStarter
```

The application will be available at:

```
http://localhost:5000
https://localhost:5001
```

---

## 🏗 Build & Production

### Build the application

```bash
dotnet build -c Release
```

### Run the production build

```bash
dotnet run --project src/QuestPdfStarter -c Release
```

---

## 🐳 Docker

### Build Docker image

```bash
docker build -t questpdf-starter:latest .
```

### Run Docker container

```bash
docker run -p 8080:8080 questpdf-starter:latest
```

### Using Docker Compose

```bash
docker-compose up -d
```

---

## 🧪 Testing

This project uses xUnit as the test runner with FluentAssertions for readable assertions.

Run tests with:

```bash
dotnet test
```

Run tests with coverage:

```bash
dotnet test /p:CollectCoverage=true /p:CoverageReportsFormat=cobertura
```

---

## 🩺 Health Check

A health check endpoint is included to verify application readiness.

**Access the API endpoint**:

```bash
GET /health
```

**Response**:
```json
{
  "status": "Healthy",
  "timestamp": "2025-01-01T10:00:00Z",
  "dotnetVersion": "9.0.0",
  "questPdfVersion": "2024.12.0",
  "uptime": "00:05:30"
}
```

Useful for Kubernetes liveness/readiness probes, container health checks, or monitoring systems.

---

## 📝 Logger

This project uses **Serilog** for structured, colorful, and configurable logging.

**Features**:

- **Environment-driven log level** (`Logging:LogLevel:Default`)
- **Console logging** with colors for development
- **File logging** for production (optional)
- **Structured logging** with context enrichment

**Usage example**:

```csharp
using ILogger logger = Log.ForContext<MyClass>();

logger.Information("PDF generation started for {DocumentId}", documentId);
logger.Warning("High memory usage detected: {MemoryMB}MB", memoryMb);
logger.Error(ex, "Failed to generate PDF for {DocumentId}", documentId);
```

**Configuration** (appsettings.json):

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    }
  }
}
```

---

## 📄 QuestPDF Usage

### Basic PDF Generation Example

```csharp
using QuestPDF.Fluent;
using QuestPDF.Helpers;
using QuestPDF.Infrastructure;

public class InvoiceDocument : IDocument
{
    public void Compose(IDocumentContainer container)
    {
        container
            .Page(page =>
            {
                page.Size(PageSizes.A4);
                page.Margin(2, Unit.Centimetre);
                page.DefaultTextStyle(x => x.FontSize(12));
                
                page.Header()
                    .Text("Invoice #12345")
                    .FontSize(20)
                    .Bold()
                    .AlignCenter();
                
                page.Content()
                    .PaddingVertical(1, Unit.Centimetre)
                    .Column(column =>
                    {
                        column.Item().Text("Customer: John Doe");
                        column.Item().Text("Date: 2025-01-01");
                        
                        column.Item().PaddingTop(1, Unit.Centimetre);
                        
                        column.Item().Table(table =>
                        {
                            table.ColumnsDefinition(columns =>
                            {
                                columns.ConstantColumn(100);
                                columns.RelativeColumn();
                                columns.ConstantColumn(100);
                            });
                            
                            // Header
                            table.Header(header =>
                            {
                                header.Cell().Element(CellStyle).Text("Item");
                                header.Cell().Element(CellStyle).Text("Description");
                                header.Cell().Element(CellStyle).Text("Price");
                            });
                            
                            // Rows
                            table.Cell().Element(CellStyle).Text("001");
                            table.Cell().Element(CellStyle).Text("Product A");
                            table.Cell().Element(CellStyle).Text("$100.00");
                        });
                    });
                
                page.Footer()
                    .AlignCenter()
                    .Text(x =>
                    {
                        x.Span("Page ");
                        x.CurrentPageNumber();
                        x.Span(" of ");
                        x.TotalPages();
                    });
            });
    }
    
    private static IContainer CellStyle(IContainer container)
    {
        return container
            .Border(1)
            .BorderColor(Colors.Grey.Lighten2)
            .Padding(5);
    }
}

// Generate PDF
var document = new InvoiceDocument();
document.GeneratePdf("invoice.pdf");
```

### License Configuration

QuestPDF requires a license for commercial use. Configure in `Program.cs`:

```csharp
// For development/testing (free)
QuestPDF.Settings.License = LicenseType.Community;

// For production (requires license key)
// QuestPDF.Settings.License = LicenseType.Professional;
```

---

## 📁 Project Structure

```
.
├── src/
│   └── QuestPdfStarter/
│       ├── Documents/          # PDF document definitions
│       ├── Services/           # Business logic
│       ├── Models/             # Data models
│       ├── Endpoints/          # API endpoints
│       └── Program.cs          # Application entry point
├── tests/
│   └── QuestPdfStarter.Tests/
│       ├── Documents/          # Document generation tests
│       └── Services/           # Service tests
├── Dockerfile                  # Multi-stage Docker build
├── docker-compose.yml          # Docker Compose configuration
├── .editorconfig              # Code style configuration
└── README.md
```

---

## 🔧 API Endpoints

### Generate Sample PDF

```bash
POST /api/pdf/invoice
Content-Type: application/json

{
  "customerId": "CUST-001",
  "items": [
    { "name": "Product A", "quantity": 2, "price": 100.00 }
  ]
}
```

**Response**: PDF file download

### Health Check

```bash
GET /health
```

---

## 🌍 Environment Variables

```bash
# Logging
Logging__LogLevel__Default=Information

# QuestPDF License
QUESTPDF_LICENSE=Community  # or Professional

# Server
ASPNETCORE_URLS=http://+:8080
ASPNETCORE_ENVIRONMENT=Production
```

---

## 🧹 Code Quality

### Format code

```bash
dotnet format
```

### Check code style

```bash
dotnet format --verify-no-changes
```

---

## 🧼 Cleanup

Remove build artifacts:

```bash
dotnet clean
```

Remove all bin and obj folders:

```bash
find . -type d -name "bin" -o -name "obj" | xargs rm -rf
```

---

## 📦 NuGet Packages

Core dependencies:
- `QuestPDF` - PDF generation engine
- `Serilog.AspNetCore` - Structured logging
- `xUnit` - Testing framework
- `FluentAssertions` - Test assertions

---

## 🎯 Use Cases

This boilerplate is perfect for:
- 📊 Report generation systems
- 🧾 Invoice and receipt generation
- 📄 Certificate generation
- 📑 Document management systems
- 🏷️ Label and barcode printing
- 📝 Contract generation

---

## 🔐 QuestPDF License Notes

- **Community License**: Free for non-commercial use, small businesses (<$1M revenue), and open-source projects
- **Professional License**: Required for larger commercial applications
- Visit [QuestPDF Licensing](https://www.questpdf.com/license/) for details

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📚 Resources

- [QuestPDF Documentation](https://www.questpdf.com/documentation/)
- [.NET Documentation](https://docs.microsoft.com/dotnet/)
- [Serilog Documentation](https://serilog.net/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
