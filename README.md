# TaskMaster Pro

[![GitHub issues](https://img.shields.io/github/issues/danielwind89/TaskMaster-Pro)](https://github.com/danielwind89/TaskMaster-Pro/issues) [![GitHub license](https://img.shields.io/github/license/danielwind89/TaskMaster-Pro)](https://github.com/danielwind89/TaskMaster-Pro/blob/main/LICENSE) [![GitHub stars](https://img.shields.io/github/stars/danielwind89/TaskMaster-Pro?style=social)](https://github.com/danielwind89/TaskMaster-Pro/stargazers)

---

## Overview

TaskMaster Pro is a modern task management application designed to help you organize, prioritize, and track your daily tasks effortlessly. Whether you're managing personal to-dos or team projects, TaskMaster Pro offers a clean and intuitive interface that keeps your workflow smooth and productive.

## Features

- Create, edit, and delete tasks with ease.
- Organize tasks into customizable projects and categories.
- Set deadlines and reminders to stay on track.
- Drag-and-drop interface for quick task prioritization.
- Dark mode and responsive design for all devices.
- Task filtering and search functionality.
- Sync across devices with cloud integration.

## Tech Stack

- **Frontend:** React, Redux, Tailwind CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB
- **Authentication:** JWT
- **Deployment:** Docker, Heroku

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/danielwind89/TaskMaster-Pro.git
   ```
2. Navigate to the project directory:
   ```bash
   cd TaskMaster-Pro
   ```
3. Install dependencies for frontend and backend:
   ```bash
   cd client && npm install
   cd ../server && npm install
   ```
4. Create a `.env` file in the `server` directory with the following variables:
   ```env
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   ```
5. Start the development servers:
   ```bash
   # In one terminal
   cd server && npm start

   # In another terminal
   cd client && npm start
   ```

## Usage

Once running, open your browser to `http://localhost:3000` to start managing your tasks. Sign up for a new account or log in to access your projects and tasks. Use the intuitive dashboard to add new tasks, set deadlines, and organize your workload.

## Screenshots

![Dashboard Screenshot](https://via.placeholder.com/800x400?text=Dashboard+Screenshot)

![Task View Screenshot](https://via.placeholder.com/800x400?text=Task+View+Screenshot)

## Contributing

Contributions are welcome! If you'd like to contribute, please follow these steps:

1. Fork the repository on GitHub.
2. Create a new branch (`git checkout -b feature/YourFeatureName`).
3. Make your changes and commit them (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/YourFeatureName`).
5. Open a pull request on [GitHub](https://github.com/danielwind89/TaskMaster-Pro/pulls).

Please ensure your code adheres to the existing code style and includes relevant tests.

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/danielwind89/TaskMaster-Pro/blob/main/LICENSE) file for details.

---

## Author

[Daniel Wind](https://github.com/danielwind89)

Created with ❤️ by danielwind89
