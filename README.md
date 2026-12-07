# Customer Tracker — Servlet / JDBC

A servlet + JDBC customer-management application: a `Clients` list backed by
a MySQL `clients` table, with list / update / delete operations working in the recovered code
(add / load are empty in the recovered code — see below)
through a servlet controller and a JDBC utility class, plus the Spring MVC
configuration and (commented-out) controller/DAO/service classes from the
same coursework.

## Origin — please read first

This is **tutorial-derived coursework** (the luv2code
"spring-mvc-crud-demo / web-customer-tracker" pattern) that Ranae worked
through during her Per Scholas training. It is **not** a production
application and **not** the Loyalty To Locs capstone — it is the
customer-tracker exercise, kept here so the work that was actually done can
be seen in one place.

**Ranae's own part:** she set the project up, configured the database,
ran it locally, and demonstrated it in her capstone video — Slide 9 shows
the live Customer Manager list, and Slide 12 shows the live Client List
with a delete operation being issued. The customer records shown in those
videos were entered locally on her own machine.

**Tutorial foundations:** the servlet/DAO pattern, the Spring MVC XML
configuration, and the `Clients`/`ClientsDbUtil` structure follow the
course tutorial, with Ranae's own client data put through them.

## What it does

- `ClientsControllerServlet` (`@WebServlet("/ClientsControllerServlet")`,
  `@Resource(name="jdbc/web_student_tracker")`) — routes LIST, ADD, LOAD,
  UPDATE, DELETE; forwards to the list view
- `ClientsDbUtil` — JDBC `SELECT` / `INSERT` / `UPDATE` / `DELETE` on the
  `clients` table (first name, last name, email)
- `Clients` — plain model class (id, first name, last name, email)
- `TestJdbc` / `TestDbServlet` / `TestServletListClients` — manual
  connection smoke checks (not automated tests)
- `webapp/WEB-INF/web.xml` — `DispatcherServlet` with
  `spring-mvc-crud-demo-servlet.xml` as its config
- `webapp/WEB-INF/spring-mvc-crud-demo-servlet.xml` — component-scan
  `com.mycapstone.springdemo`, C3P0 pool, `web_customer_tracker` database,
  Hibernate session factory, view resolver for `/WEB-INF/view/*.jsp`
- `springdemo/` — the Spring MVC side of the same exercise, from the
  `looplab/` folder: `CustomerController.java` (**entirely commented
  out**), `CustomerDAO` / `CustomerDAOImpl`, `CustomerService` /
  `CustomerServiceImpl`, the `Customer` entity, and a `TestDbServlet`

## Tech

- Java, Servlets (`javax.servlet`), JDBC (`java.sql`), Spring MVC (XML
  config only — no Spring Boot), Hibernate 5 (session factory in the XML
  config), MySQL, C3P0 connection pool, JSTL (in the views — see the
  missing-file note below)
- Databases: `clients` table via JNDI `jdbc/web_student_tracker` (servlet
  version) and `web_customer_tracker` (Spring version)

## Project layout

| Path | What it is |
| --- | --- |
| `src/com/mycapstone/servletdemo/Clients.java` | `Clients` model |
| `src/com/mycapstone/servletdemo/ClientsControllerServlet.java` | Servlet controller (LIST/ADD/LOAD/UPDATE/DELETE) |
| `src/com/mycapstone/servletdemo/ClientsDbUtil.java` | JDBC CRUD on `clients` |
| `src/com/mycapstone/servletdemo/TestDbServlet.java` | Connection smoke check (password redacted) |
| `src/com/mycapstone/servletdemo/TestServletListClients.java` | List smoke check via injected `DataSource` |
| `src/com/mycapstone/jdbc/TestJdbc.java` | JDBC connection smoke check (password redacted) |
| `webapp/WEB-INF/web.xml` | DispatcherServlet config |
| `webapp/WEB-INF/spring-mvc-crud-demo-servlet.xml` | Spring MVC + C3P0 + Hibernate config (password redacted; `.example` copy alongside) |
| `springdemo/` | Spring MVC controller/DAO/service/entity from `looplab/` (controller commented out) |

## Setup

1. Install **Java 8**, **Apache Tomcat**, and **MySQL**. (MySQL for this
   project lives on Ranae's Vegas laptop only; it is not installed on the
   machine used to organize this repository.)
2. Create the `clients` database/table and the `web_customer_tracker`
   database in MySQL, and configure the `jdbc/web_student_tracker` JNDI
   resource in Tomcat with a database user of your own. No SQL creation
   script ships with this project in the materials reviewed.
3. Set your own database password in
   `webapp/WEB-INF/spring-mvc-crud-demo-servlet.xml` (the committed file
   ships with a placeholder) and in `TestJdbc.java` / `TestDbServlet.java`
   if you run the smoke checks. **Do not reuse the tutorial default
   password** that was in the original files.
4. Deploy to Tomcat and visit the `ClientsControllerServlet` list view.

## Working vs. planned

**Working (demonstrated):** the Client List and (in the video) the add/edit
flow,
as shown running live at `localhost:8097` in the capstone video (Slides 9
and 12, including a delete
operation). The add/edit flow was shown running in the video, but `addClient` and
`loadClient` are empty in the recovered code, so that flow is Reported from
video only — it is not demonstrated from this code alone. The Spring MVC
configuration and the DAO/service classes are present as code; the
`CustomerController` itself is commented out, so the Spring MVC list endpoint
is **not** demonstrated as working from this code alone.

**Not present / planned only:** `list-clients.jsp` — see below. There is no
build file, no tests, no authentication, and no deployment in the materials
reviewed.

## Known limitations — please read

- **`list-clients.jsp` is NOT FOUND in the materials reviewed.** The
  `ClientsControllerServlet` forwards to `/list-clients.jsp`, but that file
  does not exist in the repository tree or in any archive that was opened.
  The Client List **does** render in the capstone video, so the version
  that ran locally on Ranae's machine had it — it is simply not in the
  materials reviewed here. It has **not** been invented or recreated in
  this repository. The closest surviving file is `list-students.jsp` in
  the separate Vanguard Insurance portal project (same JSTL pattern,
  different data).
- The Spring `CustomerController.java` is entirely commented out.
- No `pom.xml` / `build.gradle`; no JSP views for the Spring view resolver
  (`/WEB-INF/view/*.jsp` does not exist in the materials reviewed). Recovery
  first: check the Las Vegas laptop before reconstructing any view or
  uncommenting the controller; any reconstruction will be labeled NEW
  IMPLEMENTATION. Not done yet.
- Only the servlet version uses JNDI (`jdbc/web_student_tracker`). The
  Spring version uses a direct C3P0 URL to `web_customer_tracker` and no
  JNDI. (An earlier draft of this README said the two versions share the
  JNDI name — that was wrong.)
- **Empty methods in the recovered code:** `addClient` and `loadClient` in
  `ClientsControllerServlet.java` (lines 88–94) hold only placeholder
  comments, so ADD and LOAD return a blank page in this copy. UPDATE has
  no way to be reached, because LOAD, which fills the edit form, is empty.
  Recovery first: check the Las Vegas laptop's Eclipse workspace and
  Tomcat webapps for the complete version before reconstructing anything;
  any reconstruction will be labeled NEW IMPLEMENTATION. Not done yet.
- **`context.xml` is not in this repository.** The servlet's JNDI resource
  `jdbc/web_student_tracker` needs a Tomcat `context.xml`, which is not in
  the materials reviewed. No SQL creates the `clients` table either.
- `doPost` with no `command` parameter used to throw a
  NullPointerException; fixed December 6, 2026 by defaulting a null command
  to LIST, matching `doGet`.
- Two `TestDbServlet` classes exist in the same package
  (`com.mycapstone.testdb`), one under `src/` and one under `springdemo/`
  — compiling both together is a duplicate-class error. One also declares
  a package that does not match its folder.
- `Customer.java` at the original repository root (`package
  ShoppingCartInvoice`) is **not** included here — it is a shopping-cart
  invoice exercise, not part of the customer tracker.

## Credentials redacted

The password value was removed from these files (names/lines only — no
values are reproduced anywhere in this repository):

- `webapp/WEB-INF/spring-mvc-crud-demo-servlet.xml` — the `password`
  property of the `myDataSource` bean → placeholder
  `YOUR_MYSQL_PASSWORD` (no angle brackets, so the XML parses). Rotate the
  live database user's password.
- `src/com/mycapstone/jdbc/TestJdbc.java` — the `pass` string →
  placeholder.
- `src/com/mycapstone/servletdemo/TestDbServlet.java` — the `pass` string
  → placeholder.
- `springdemo/controller/mycapstone/testdb/TestDbServlet.java` — the
  `pass` string → placeholder.

## Source

Organized from the backup of `Loyaltytolocs/LoyaltyToLocs` — the servlet
files at the root of the default branch `Loyaltytolocs-patch-1`, and the
Spring MVC classes from `looplab/com/mycapstone/springdemo/` on branch
`Loylaty-To-Locs-Ecommerce-Project` (PR #2, open/unmerged). See
`SOURCE-PATHS.md` for the file-by-file source mapping and the history
note. No original Git history was carried into this staging copy (the
files were extracted file-by-file from the backup); the full original
history is preserved in the backup mirror.
