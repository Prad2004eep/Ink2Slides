# Ink2Slides

A modern web application for converting handwritten notes and text into beautiful, professional presentations. Built with React, TypeScript, and Vite, Ink2Slides leverages the power of modern web technologies to transform your ideas into stunning slides with ease.

## 🚀 Features

- **Handwriting to Digital Text**: Convert your handwritten notes into digital text
- **Presentation Generation**: Automatically create slides from your content
- **Modern UI/UX**: Built with Radix UI and Tailwind CSS for a polished look and feel
- **Responsive Design**: Works seamlessly on desktop and tablet devices
- **PDF Export**: Save your presentations as PDF files
- **Real-time Collaboration**: Powered by Supabase for real-time updates

## 🛠️ Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **UI Components**: Radix UI, Tailwind CSS, Framer Motion
- **State Management**: React Hooks, React Context
- **Routing**: React Router v6
- **Form Handling**: React Hook Form with Zod validation
- **Backend**: Supabase (Auth, Database, Storage)
- **PDF Generation**: PDFKit, pptxgenjs
- **Build Tool**: Vite

## 📦 Prerequisites

- Node.js (v16 or later)
- npm or yarn
- Supabase account (for backend services)

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ink2slides.git
   cd ink2slides
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory and add your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Open in your browser**
   The application will be available at `http://localhost:5173`

## 🏗️ Building for Production

To create a production build:

```bash
npm run build
# or
yarn build
```

The build artifacts will be stored in the `dist/` directory.

## 🧪 Running Tests

```bash
npm test
# or
yarn test
```

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guidelines](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Vite](https://vitejs.dev/) for the amazing build tooling
- [Radix UI](https://www.radix-ui.com/) for accessible UI primitives
- [Tailwind CSS](https://tailwindcss.com/) for utility-first CSS
- [Supabase](https://supabase.com/) for the backend services
