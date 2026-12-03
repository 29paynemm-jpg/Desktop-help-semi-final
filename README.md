# School IT Help Desk

The project provides a Flask help desk with public ticket submission, a staff
dashboard, session-based staff authentication, technician assignment, and ticket
status updates.

## Setup

Use Python 3.9 or newer. From the project directory, create and activate a virtual
environment, then install the application dependency:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

By default, the database is created at `instance\help_desk.sqlite`. Set
`HELP_DESK_DATABASE` to use a different path. Relative database paths are resolved
under the Flask instance directory, and parent directories are created as needed.
Initialize or migrate the schema with:

```powershell
flask --app app init-db
```

Run the test suite with:

```powershell
python -m unittest discover -s tests -v
```

The schema stores timestamps as UTC ISO-8601 text with a trailing `Z`. Database
initialization records applied schema migrations and preserves existing tickets.
New tickets may include an optional requester email; ticket input is checked on the
server for email validity and field-length limits.

Create the first staff account using the interactive CLI (there is no default
account or password):

```powershell
flask --app app create-user
```

Ticket submission remains public. Dashboard reads, technician listing, and ticket
updates require a signed-in active `technician` or `admin` account. Staff sessions
use CSRF tokens for mutations. Set `HELP_DESK_SECRET_KEY` to a stable, private
random value in production; when serving exclusively over HTTPS, set
`HELP_DESK_COOKIE_SECURE=true`.

The staff dashboard loads `GET /api/tickets` (`{"tickets": [...]}`) and
`GET /api/tickets/<ticket_id>` (`{"ticket": {...}}`). Both include requester and
technician details. Staff update tickets using `PATCH /api/tickets/<ticket_id>`
with a JSON object containing `status`, `assigned_technician_id`, and/or
`resolution_notes`. Assignment IDs must be JSON integers for active technicians or
`null` to unassign.

Allowed status transitions are `open → in_progress`, `in_progress → resolved`,
`resolved → in_progress` (reopen), and `resolved → closed`; closed tickets are
terminal. Resolving requires resolution notes. Reopening clears the resolution
notes and resolved timestamp. The same transition rules are enforced in the
application and by a SQLite trigger.

## Run the server

Start the Flask development server from the project directory:

```powershell
flask --app app run --debug
```

The home page is available at `http://127.0.0.1:5000/`, and the health check is
available at `http://127.0.0.1:5000/health`.
