# 🚀 Getting Started & Authentication

This guide covers getting started with IRAJ Task Manager, navigating the application, authenticating accounts, and understanding role permissions.

---

## 1. Account Registration & Login

When accessing IRAJ Task Manager for the first time:
1. Navigate to the `/login` screen.
2. If you do not have an account, click **"Sign Up"** or visit `/register`.
3. Provide your Full Name, Email and Password.
4. **First Account**: The first registered user becomes the **Super Admin**. Everyone who registers after that starts as a **Developer** until a Super Admin or Admin changes their role.

---

## 2. Social & OAuth Integrations

You can sign in using third-party identity providers if configured in the environment:
- **Google Sign-In**: Click "Continue with Google".
- **GitHub**: Authenticate via GitHub OAuth.
- **GitLab**: Authenticate via GitLab OAuth.

> *Note for Administrators*: To activate OAuth buttons, configure `GOOGLE_CLIENT_ID`, `GITHUB_CLIENT_ID`, and `GITLAB_CLIENT_ID` in your `.env` file along with their respective secrets.

---

## 3. Role-Based Access Control (RBAC)

There are nine built-in roles. These are their default permissions:

| Role | Create tasks | Edit any task | Delete tasks | Create projects | Create teams | Manage users |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Super Admin** | Yes | Yes | Yes | Yes | Yes | Yes |
| **Admin** | Yes | Yes | Yes | Yes | Yes | Yes |
| **Manager** | Yes | Yes | Yes | Yes | Yes | - |
| **Product Owner** | Yes | Yes | Yes | Yes | - | - |
| **Scrum Master** | Yes | Yes | - | - | Yes | - |
| **QA Engineer** | Yes | Yes | - | - | - | - |
| **Developer** | - | - | - | - | - | - |
| **Designer** | - | - | - | - | - | - |
| **Viewer** | - | - | - | - | - | - |

- **Super Admin only**: Assign the Admin and Super Admin roles, edit those accounts, and export or restore the database. Managing roles is also Super Admin only unless a custom role is given that permission.
- **Super Admin and Admin**: Can open every project. Everyone else sees only projects they own or belong to, directly or through a team.
- **Developer and Designer**: Can update the status and details of tasks assigned to them, but not the assignee, priority or deadline.
- **Viewer**: Meant for read-only access.
- **Custom roles**: A Super Admin can create new roles and change the permissions of any role except Super Admin.

Each project also has its own member roles (admin, lead, contributor, member and viewer). Project owners, admins and leads can edit any task in that project.

---

## 4. UI Layout & Navigation

### Left Navigation Sidebar
- **Expand / Collapse Toggle**: Click the sidebar collapse button or icon to collapse the sidebar into a compact view (80px width) or expand it (256px width) for maximum screen real estate.
- **Main Navigation Items**:
  - **Dashboard**: High-level overview of active projects, metrics, recent tasks, and activity feed.
  - **Projects**: Central directory of all team projects.
  - **Board**: Interactive Kanban board for tracking task statuses.
  - **Planning**: Sprint roadmap and milestone planning.
  - **Graph**: Visual task dependency graph powered by Dagre and React Flow.
  - **Calendar**: Deadlines and milestone timeline view.
  - **Documents**: Central wiki for PRDs, architectural guides, and meeting notes.
  - **Teams**: Manage team structures, domains, and member memberships.
  - **Admin** *(Super Admins, Admins and roles that manage users or roles)*: User account directory and access control.

### Top Header Bar
- **Global Search (`Cmd/Ctrl + K`)**: Instant search across tasks, projects, documents, and users.
- **Notifications Bell**: Dropdown feed showing task assignments, status changes, and mentions.
- **Theme Toggle**: Switch between Light Mode, Dark Mode, and High Contrast theme settings.
- **User Avatar Menu**: Quick access to your User Profile and sign-out option.
