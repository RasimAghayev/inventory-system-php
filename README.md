# inventory-system-php

![Views](https://hits.sh/github.com/RasimAghayev/inventory-system-php.svg?label=views&color=777bb4)

A PHP inventory management system with REST API.

## Overview

This project provides a RESTful API for inventory management built with PHP 8.2+. It includes functionality for managing products, categories, stock levels, and inventory transactions.

## Stack

- PHP 8.2+
- Composer for dependency management
- PHPUnit for testing
- MySQL/PostgreSQL (production) / SQLite (development)

## Project Structure

```
inventory-system-php/
├── src/                    # Application source code
├── tests/                  # PHPUnit tests
├── composer.json           # PHP dependencies
├── .github/
│   ├── workflows/          # GitHub Actions CI/CD
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   └── dependabot.yml      # Dependabot configuration
├── .gitlab-ci.yml          # GitLab CI configuration
└── README.md               # This file
```

## Getting Started

### Prerequisites

- PHP 8.2+
- Composer
- Database (MySQL, PostgreSQL, or SQLite)

### Installation

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/inventory-system-php.git
cd inventory-system-php

# Install dependencies
composer install

# Configure environment
cp .env.example .env  # if exists
# Edit .env with your database credentials

# Run database migrations (if applicable)
# php bin/console doctrine:migrations:migrate

# Start development server
php -S localhost:8000 -t public
```

### Running Tests

```bash
# Run all tests
vendor/bin/phpunit

# Run with coverage
vendor/bin/phpunit --coverage-html coverage
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/products | List all products |
| POST | /api/products | Create a product |
| GET | /api/products/{id} | Get a product |
| PUT | /api/products/{id} | Update a product |
| DELETE | /api/products/{id} | Delete a product |
| GET | /api/categories | List categories |
| GET | /api/stock | Check stock levels |
| POST | /api/transactions | Record inventory transaction |

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support options and resources.

## Security

See [SECURITY.md](SECURITY.md) for our security policy and vulnerability reporting process.