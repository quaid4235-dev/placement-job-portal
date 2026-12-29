\# Internship Placement Portal



A Job and Application Tracker Portal developed as part of the Internship Placement program.



\## Technology Stack



\- \*\*Backend:\*\* Laravel 13

\- \*\*Frontend:\*\* Vue 3

\- \*\*Frontend Integration:\*\* Inertia.js

\- \*\*Styling:\*\* Tailwind CSS

\- \*\*Database:\*\* MySQL 8.4

\- \*\*Build Tool:\*\* Vite

\- \*\*Package Managers:\*\* Composer and npm



\## Prerequisites



\- PHP 8.3 or higher

\- Composer

\- Node.js 18 or higher

\- npm

\- MySQL



\## Installation



1\. Clone the repository:



&#x20;  ```bash

&#x20;  git clone YOUR\_REPOSITORY\_URL

&#x20;  cd placement-job-portal

&#x20;  ```



2\. Install PHP dependencies:



&#x20;  ```bash

&#x20;  composer install

&#x20;  ```



3\. Create the environment file:



&#x20;  ```bash

&#x20;  cp .env.example .env

&#x20;  ```



&#x20;  On Windows CMD, use:



&#x20;  ```cmd

&#x20;  copy .env.example .env

&#x20;  ```



4\. Generate the application key:



&#x20;  ```bash

&#x20;  php artisan key:generate

&#x20;  ```



5\. Install frontend dependencies:



&#x20;  ```bash

&#x20;  npm install

&#x20;  ```



6\. Build frontend assets:



&#x20;  ```bash

&#x20;  npm run build

&#x20;  ```



7\. Configure your MySQL database credentials in `.env`.



8\. Run database migrations when the database is configured:



&#x20;  ```bash

&#x20;  php artisan migrate

&#x20;  ```



9\. Start the development server:



&#x20;  ```bash

&#x20;  php artisan serve

&#x20;  ```



\## Development



Run the frontend development server in a separate terminal:



```bash

npm run dev

```



\## Git Workflow



\- `main` — stable project branch.

\- `develop` — development integration branch.

\- `feat/w1-project-bootstrap` — Week 1 project bootstrap work.



\## Security



\- Never commit `.env` or other files containing secrets.

\- Keep `vendor/` and `node\_modules/` out of version control.

\- Use `.env.example` for safe configuration references.



\## Project Status



Week 1 – Step 1: Project bootstrap and development environment setup.



