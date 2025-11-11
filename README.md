# HalfHour

**Private scheduled meetings with no email and no trail.**

HalfHour is a privacy-first meeting scheduling platform that enables encrypted, anonymous meetings with Internet strangers without sharing personal information beforehand.

## Features

- 🔒 **End-to-End Encryption**: All meeting data is encrypted using client-side cryptography
- 🎭 **Anonymous**: No email or personal information required
- 🔑 **Password-Protected**: Secure access via password-based authentication
- 👥 **Two-Role System**: Separate interfaces for meeting organisers and attendees
- 📊 **Statistics Dashboard**: View meeting and invitation trends
- 🎨 **Modern UI**: Built with Tailwind CSS and DaisyUI
- ⚡ **Real-time Updates**: Powered by SvelteKit and SurrealDB

## Tech Stack

- **Frontend**: SvelteKit 5, Svelte 5
- **Styling**: Tailwind CSS 4, DaisyUI
- **Database**: SurrealDB (with WASM client support)
- **Cryptography**: @noble/curves, @noble/hashes, hash-wasm, jose
- **Charts**: LayerCake
- **Icons**: Lucide Svelte
- **Fonts**: Inter Variable, JetBrains Mono Variable

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- npm

### Installation

1. Clone the repository:

```sh
git clone https://github.com/halfhourhq/halfhour-web.git
cd halfhour-web
```

2. Install dependencies:

```sh
npm install
```

3. Set up environment variables:
   Create a `.env` file in the root directory with necessary configuration (see `.env.example`).

### Development

Start the development server:

```sh
npm run dev
```

The app will be available at `http://localhost:5173` (or the port shown in your terminal).

To open the app in a new browser tab automatically:

```sh
npm run dev -- --open
```

### Building for Production

Create a production build:

```sh
npm run build
```

Preview the production build:

```sh
npm run preview
```

### Code Formatting

Format code with Prettier:

```sh
npm run format
```

Check code formatting:

```sh
npm run lint
```

## Project Structure

```
halfhour-web/
├── src/
│   ├── lib/           # Shared components and utilities
│   ├── routes/        # SvelteKit routes
│   │   ├── attendee/  # Attendee interface
│   │   ├── create/    # Meeting creation
│   │   ├── meeting/   # Active meeting interface
│   │   ├── organiser/ # Organiser interface
│   │   └── respond/   # Response handling
│   ├── app.css        # Global styles
│   └── app.html       # HTML template
├── static/            # Static assets
└── Dockerfile         # Container configuration
```

## Deployment

This project uses `@sveltejs/adapter-node` for deployment. The application can be:

- Deployed to any Node.js hosting platform
- Containerized using the included Dockerfile

See the [SvelteKit deployment documentation](https://kit.svelte.dev/docs/adapters) for more deployment options.

## License

This project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0). See the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Security

If you discover a security vulnerability, please report it responsibly by contacting the maintainers directly rather than opening a public issue.
