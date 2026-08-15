# LeaveFlow API

LeaveFlow is a Spring Boot REST API for managing employees and their leave requests. It supports leave submission, approval, rejection, cancellation, balance tracking, overlap prevention, validation, and paginated reporting.

## Features

- Employee CRUD operations
- Submit annual, sick, maternity, paternity, or unpaid leave
- Approve, reject, or cancel requests
- Automatically deduct approved annual leave
- Prevent overlapping leave requests
- Prevent requests that exceed available annual leave
- Filter requests by status
- Pagination and sorting
- Consistent JSON error responses
- H2 demo database, five integration tests, Docker, and GitHub Actions CI

## Technology

Java 17, Spring Boot 3.5.16, Spring Web, Spring Data JPA, Bean Validation, H2, Maven, JUnit 5, and MockMvc.

## Run locally

```bash
git clone https://github.com/Pennymic81/leaveflow-api.git
cd leaveflow-api
mvn spring-boot:run
```

The API runs at `http://localhost:8080`.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/employees` | List employees |
| POST | `/api/v1/employees` | Create employee |
| GET | `/api/v1/employees/{id}` | View employee and balance |
| PUT | `/api/v1/employees/{id}` | Update employee |
| DELETE | `/api/v1/employees/{id}` | Delete employee |
| GET | `/api/v1/leave-requests?status=PENDING` | List/filter requests |
| POST | `/api/v1/leave-requests` | Submit leave |
| PATCH | `/api/v1/leave-requests/{id}/decision` | Approve or reject |
| PATCH | `/api/v1/leave-requests/{id}/cancel` | Cancel pending request |

## Example leave request

```json
{
  "employeeId": 1,
  "type": "ANNUAL",
  "startDate": "2027-03-10",
  "endDate": "2027-03-14",
  "reason": "Family event"
}
```

Approve it with:

```json
{"status": "APPROVED", "comment": "Approved by HR"}
```

## Test and package

```bash
mvn test
mvn clean package
```

## H2 console

Open `http://localhost:8080/h2-console` and use JDBC URL `jdbc:h2:mem:leaveflow`, username `sa`, and a blank password.

## Author

Paul Michael Adekunle — Computer Science graduate, QA professional, and backend developer.

## License

MIT
