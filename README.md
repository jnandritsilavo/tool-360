# 360 Feedback Manager

[![Database](https://img.shields.io/badge/Database-MySQL%20%7C%20PostgreSQL%20%7C%20SQL%20Server-blue)](https://github.com/jnandritsilavo/tool-360)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Concept-orange)](https://github.com/jnandritsilavo/tool-360)

A platform for managing 360-degree evaluations: collecting, anonymizing and reporting multi-source feedback for professional development.

## Contents

- [Overview](#overview)
- [Key features](#key-features)
- [Database design](#database-design)
- [Installation](#installation)
- [Use cases](#use-cases)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Overview

360 Feedback Manager digitizes and automates multi-source evaluation in organizations. It collects anonymous feedback from several groups of respondents (managers, peers, direct reports, internal clients) and produces personalized analysis reports.

### The problem

Organizations face several challenges when running 360-degree evaluations:

- **Administrative burden**: manual handling takes 15 to 20 hours per campaign for 50 employees.
- **Anonymity is hard to guarantee**: respondents fear being identified.
- **Hard to synthesize**: feedback is difficult to aggregate into something actionable.
- **No follow-up**: reminders are not automated.

### The solution

- Full automation of the evaluation workflow.
- Algorithmic anonymization based on aggregation with configurable thresholds.
- Real-time dashboards to follow campaigns.
- Personalized reports with statistics and charts.
- Automatic notifications and a reminder system.

## Key features

### Users and permissions

- Multi-role system (HR Admin, Manager, Employee).
- Secure authentication with hashed passwords.
- Fine-grained permissions per role.
- Rich user profiles (department, position, seniority).

### Campaign setup

- Campaigns with defined periods.
- Selection of evaluated employees and respondents.
- Configurable competency framework.
- Configurable anonymity threshold (default: at least 3 respondents).

### Competency framework

- A library of competencies organized by domain: leadership, communication, technical skills, collaboration, problem solving and time management.
- Configurable rating scales (1-5, 1-10, qualitative).
- Support for custom competencies.

### Feedback collection

- Responsive questionnaire interface.
- Closed questions (rating scales) and open questions (comments).
- Automatic saving of answers in progress and a progress indicator.
- Automatic reminders for non-respondents.

### Anonymization and aggregation

- Results are grouped by respondent category: Manager, Peer, Subordinate, Internal Client and Self.
- A category is shown only when it has at least 3 responses.
- Statistical aggregation: mean, median and standard deviation.
- Data that does not reach the threshold is masked.

### Reporting

- A personalized dashboard for each evaluated person.
- Charts by competency and by category.
- Comparison with organization-wide averages.
- Summary of anonymized qualitative comments.
- PDF report export.

### Notifications

- Email notifications (invitation, reminder, report available) and in-app notifications.
- Customizable email templates.
- Full communication history.

### Administration

- Administrator dashboard with real-time KPIs: participation rate, responses per category and progress per participant.
- Targeted reminders.
- Campaign history and archiving.
- Usage statistics.

## Database design

The schema has more than 20 interconnected tables with full referential integrity: auto-incremented primary keys, foreign keys with ON DELETE CASCADE / SET NULL, indexes on frequently queried columns and uniqueness constraints.

The full entity-relationship diagram is in [database_diagram.md](database_diagram.md).

### Reference module

- `roles`: user roles (Admin, HR_Manager, Manager, Employee)
- `departments`: organizational departments
- `competency_domains`: competency domains
- `competencies`: competency library

### Users module

- `users`: user accounts
- `user_roles`: user-role association (many-to-many)

### Campaigns module

- `campaign_statuses`: Draft, Active, Closed, Archived
- `campaigns`: evaluation campaigns
- `campaign_participants`: evaluated employees
- `campaign_competencies`: competencies evaluated in a campaign
- `respondent_categories`: respondent categories

### Feedback module

- `feedback_invitations`: invitations to give feedback
- `competency_responses`: quantitative answers (scores)
- `qualitative_comments`: qualitative comments

### Aggregation module

- `aggregated_results`: results aggregated by competency and category
- `generated_reports`: generated PDF reports

### System module

- `notifications`: notification system
- `audit_logs`: audit trail

## Installation

### Requirements

- MySQL 8.0+, PostgreSQL 13+ or SQL Server 2019+
- A SQL client (MySQL Workbench, pgAdmin, SSMS)
- Optional: Docker for an isolated environment

### Steps

1. Clone the repository.

```bash
git clone https://github.com/jnandritsilavo/tool-360.git
cd tool-360
```

2. Run the script for your database engine.

```bash
# MySQL
mysql -u root -p < feedback360_mysql.sql

# PostgreSQL
psql -U postgres -d postgres -f feedback360_postgresql.sql

# SQL Server
sqlcmd -S localhost -U sa -P YourPassword -i feedback360_sqlserver.sql
```

3. Check that the tables were created. You should see 20 tables.

```sql
-- MySQL / PostgreSQL
SELECT COUNT(*) FROM information_schema.tables
WHERE table_schema = 'feedback360';

-- SQL Server
SELECT COUNT(*) FROM sys.tables;
```

4. Optional sample data. The scripts include 4 user roles, 4 campaign statuses, 5 respondent categories, 6 competency domains and 11 example competencies.

## Use cases

### Launching an annual campaign

1. An HR admin creates a campaign (for example "Annual evaluation 2024") with dates from 1 to 31 March.
2. They select 50 employees to evaluate and 8 competencies from the framework.
3. The system generates 250 invitations (5 respondents for each of the 50 employees) and sends the invitation emails.
4. Reminders go out on day 7 and day 14 to non-respondents.

### Feedback for a manager

A sales manager is evaluated by 1 manager, 3 peers, 4 direct reports and a self-evaluation. With 8 of 9 responses (89% participation), the report includes average scores per competency, self versus others comparison, the gap between the manager's and the team's perception, anonymized comments per category and a suggested development plan.

### Protecting anonymity

If an employee has only 2 peers in the department, the threshold of 3 is not reached. Peer scores are not displayed and the report shows an "insufficient data to guarantee anonymity" message. Other categories remain visible.

## Roadmap

### Phase 1: MVP (current)

- [x] Complete database architecture
- [x] Multi-engine SQL scripts
- [x] Technical documentation

### Phase 2: Backend (in progress)

- [ ] REST API (Node.js/Express or Python/FastAPI)
- [ ] JWT authentication
- [ ] CRUD endpoints for all entities
- [ ] Aggregation and anonymization algorithm
- [ ] Email notification system

### Phase 3: Frontend

- [ ] Admin interface (React or Vue.js)
- [ ] HR dashboard
- [ ] Questionnaire interface
- [ ] Report visualizations (Chart.js or D3.js)
- [ ] Mobile application (React Native)

### Phase 4: Advanced features

- [ ] Machine learning recommendations
- [ ] Excel/CSV export of aggregated data
- [ ] HRIS integration (Workday, SAP SuccessFactors)
- [ ] Development plan management
- [ ] Advanced analytics (trends, predictions)

### Phase 5: Optimization

- [ ] Redis cache
- [ ] CDN for static files
- [ ] Automated tests (Jest, Pytest)
- [ ] CI/CD (GitHub Actions)
- [ ] Monitoring (Prometheus, Grafana)

## Contributing

Contributions are welcome.

1. Fork the project.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch and open a pull request.

Guidelines:

- Respect the existing database structure.
- Document every new column or table.
- Test SQL scripts on all three database engines.
- Update the ER diagram when the schema changes.

## License

This project is released under the MIT license. See [LICENSE](LICENSE) for details.
