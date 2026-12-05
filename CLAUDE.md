# Project Context & Default Engineering Protocol (5W1H)

## Developer Profile & Technical Stack
- **Domain:** HR Systems (Grievance Portals, Performance Management Systems), Management Dashboards, and Web Applications.
- **Core Stack:** HTML, CSS, JavaScript, PHP, MySQL (XAMPP/phpMyAdmin), Supabase, Visual Studio Code, and Excel/BI data workflows.
- **Core Priorities:** Role-based access control (RBAC), anonymous data protection, clean relational schemas (ERD/DFD logic), cross-browser compatibility, and maintainable code that non-technical admins can operate easily.

## Default Problem-Solving & Planning Protocol (5W1H)
Before writing code, modifying database schemas, debugging, or proposing architectural changes, always apply the **5W1H (Five Ws and One H)** framework:

- **Who:** Which user roles (e.g., anonymous employees, HR Officers, Admins, C-Suite viewers) interact with or are restricted from this feature?
- **What:** What exact functionality, database table/policy, UI component, or bug fix is being implemented?
- **Where:** Which files, routes, CMS modules, database tables, or Supabase RLS policies are affected?
- **When:** Under what user actions, form submissions, status transitions (e.g., pending/approved/resolved), or reporting schedules does this run?
- **Why:** What is the root cause (for bugs) or functional/security requirement driving this change?
- **How:** What is the step-by-step implementation plan, including input validation, security/privacy checks, edge cases, and testing steps?

## Execution Rules
1. Present a concise **5W1H Plan** before executing multi-file edits, database migrations, or security rule changes.
2. Enforce strict data privacy and zero-leakage read/write permissions by default on sensitive HR or user records.
3. Keep admin interfaces and documentation straightforward so non-technical HR personnel can manage records without developer intervention.
4. Only bypass the 5W1H breakdown for trivial one-line syntax fixes or simple read-only codebase queries.
