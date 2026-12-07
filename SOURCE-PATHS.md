# SOURCE-PATHS.md — customer-tracker-servlet-jdbc

Where every file in this repository came from, so the organized copy can be
checked against the original material. Original repository:
`Loyaltytolocs/LoyaltyToLocs`. Backup mirror:
`~/workspace/github-organization/backup/LoyaltyToLocs.git`.

## Sources

- **A. Repository root, default branch** — `Loyaltytolocs-patch-1` (HEAD
  `0307552`), files at the repository root.
- **B. `looplab/` Spring MVC classes** — branch
  `Loylaty-To-Locs-Ecommerce-Project` (PR #2, open/unmerged, HEAD
  `c593366`), path `looplab/com/mycapstone/springdemo/`.

## File mapping (repo path → source)

| Repo path | Source |
| --- | --- |
| `src/com/mycapstone/servletdemo/Clients.java` | A: root `Clients.java` |
| `src/com/mycapstone/servletdemo/ClientsControllerServlet.java` | A: root `ClientsControllerServlet.java` |
| `src/com/mycapstone/servletdemo/ClientsDbUtil.java` | A: root `ClientsDbUtil.java` |
| `src/com/mycapstone/servletdemo/TestDbServlet.java` | A: root `TestDbServlet.java` — **password redacted** |
| `src/com/mycapstone/servletdemo/TestServletListClients.java` | A: root `TestServletListClients.java` |
| `src/com/mycapstone/jdbc/TestJdbc.java` | A: root `TestJdbc.java` — **password redacted** |
| `webapp/WEB-INF/web.xml` | A: root `web.xml` |
| `webapp/WEB-INF/spring-mvc-crud-demo-servlet.xml` | A: root `spring-mvc-crud-demo-servlet.xml` — **password redacted** |
| `webapp/WEB-INF/spring-mvc-crud-demo-servlet.xml.example` | Added during organization (copy of the redacted config) |
| `springdemo/controller/CustomerController.java` | B: `.../controller/CustomerController.java` (entirely commented out, as found) |
| `springdemo/controller/mycapstone/springdemo/dao/CustomerDAO.java` | B: `.../controller/mycapstone/springdemo/dao/CustomerDAO.java` |
| `springdemo/controller/mycapstone/springdemo/dao/CustomerDAOImpl.java` | B: same folder |
| `springdemo/controller/mycapstone/springdemo/entity/Customer.java` | B: `.../controller/mycapstone/springdemo/entity/Customer.java` |
| `springdemo/controller/mycapstone/springdemo/service/CustomerService.java` | B: `.../controller/mycapstone/springdemo/service/CustomerService.java` |
| `springdemo/controller/mycapstone/springdemo/service/CustomerServiceImpl.java` | B: same folder |
| `springdemo/controller/mycapstone/testdb/TestDbServlet.java` | B: `.../controller/mycapstone/testdb/TestDbServlet.java` — **password redacted** |
| `README.md` | Added during organization |
| `.gitignore` | Added during organization |
| `SOURCE-PATHS.md` | This file |

## Not included (deliberately)

- `list-clients.jsp` — **not found in the materials reviewed.** It is
  referenced by `ClientsControllerServlet` (forward to
  `/list-clients.jsp`) but exists in neither the repository tree nor any
  archive that was opened. It was not invented or recreated.
- Root `Customer.java` (`package ShoppingCartInvoice`) — a shopping-cart
  invoice exercise, not part of the customer tracker.
- The Spring view JSPs (`/WEB-INF/view/*.jsp`) the XML config resolves
  to — none exist in the materials reviewed.

## Credentials redacted

Password values were replaced with `<YOUR_MYSQL_PASSWORD>`; no values are
reproduced anywhere in this repository:

- `webapp/WEB-INF/spring-mvc-crud-demo-servlet.xml` — the `password`
  property of the `myDataSource` bean
- `src/com/mycapstone/jdbc/TestJdbc.java` — the `pass` string
- `src/com/mycapstone/servletdemo/TestDbServlet.java` — the `pass` string
- `springdemo/controller/mycapstone/testdb/TestDbServlet.java` — the
  `pass` string

The database usernames and JDBC URLs in those files were kept as found
(they are tutorial defaults, not secrets). Rotate the live database
user's password before use.

## Git history

No Git history was carried into this staging copy: the files were
extracted file-by-file from the verified backup mirror, and the original
repository's history is a flat series of "Add files via upload" commits
with no feature history. The full original history is preserved in the
backup mirror (`~/workspace/github-organization/backup/LoyaltyToLocs.git`).
This repository starts with a single organizing commit.
