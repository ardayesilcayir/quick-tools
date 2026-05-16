# QuickTools 🛠️

![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)

A privacy-first, browser-based tools platform. **QuickTools** provides essential file conversion and developer utilities directly in your browser. Files are **never uploaded to any server**, ensuring 100% privacy, instant processing, and zero server costs.

## 🚀 Features

### 📄 PDF Tools
- **Merge PDF**: Combine multiple PDF files into a single document instantly.
- **Split PDF**: Extract specific pages or separate a PDF into multiple files.
- **Rotate PDF**: Easily rotate PDF pages by 90°, 180°, or 270°.

### 🖼️ Image Tools
- **Compress Image**: Reduce image file size without losing noticeable quality.
- **Resize Image**: Change image dimensions directly in the browser.
- **PNG to WebP**: Modernize your images by converting PNGs to the efficient WebP format.
- **JPG to PNG**: Convert JPEG images to high-quality PNGs with ease.

### 💻 Developer Tools
- **JSON Formatter**: Format, validate, prettify, and minify JSON strings.
- **Base64 Encoder/Decoder**: Encode or decode text and files to/from Base64.
- **UUID Generator**: Instantly generate robust UUID v4 identifiers.

## 🛡️ Key Principles

- **Privacy First**: All processing happens entirely within your device's browser. Your files and data never leave your computer.
- **No Server Costs**: Fully client-side processing means this platform can run continuously for free.
- **Instant Processing**: No more waiting for uploads or downloads—everything happens instantly in memory.

## 🛠️ Tech Stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **PDF Processing**: [pdf-lib](https://pdf-lib.js.org/)
- **Image Processing**: Canvas API & [browser-image-compression](https://www.npmjs.com/package/browser-image-compression)

## 🏁 Getting Started

### Prerequisites

Make sure you have installed:
- [Node.js](https://nodejs.org/) (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/quick-tools.git
cd quick-tools
```

2. Install dependencies:
```bash
npm install
```

3. Setup environment variables:
```bash
cp .env.example .env.local
```

4. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 📦 Deployment

This project is highly optimized for deployment on platforms like [Netlify](https://www.netlify.com/) and [Vercel](https://vercel.com/). 

**To deploy on Netlify:**
1. Connect your GitHub repository.
2. Build command: `npm run build`
3. Publish directory: `.next`

## ⚙️ Project Structure

```text
quick-tools/
├── app/                  # Next.js App Router pages (routes, layout, SEO configs)
├── src/
│   ├── components/       # Reusable React components (UI, Tool forms, etc.)
│   └── lib/              # Utility functions and tool configurations
├── public/               # Static assets
└── package.json          # Project dependencies and scripts
```

## 📈 SEO & Performance

Built with growth in mind, QuickTools includes:
- **Dynamic Sitemap & Robots.txt**: Auto-generated paths for all tools.
- **Microdata & JSON-LD**: Embedded FAQ schemas to win rich snippets.
- **Lighthouse Optimized**: Targets 90+ Performance and 95+ SEO scores.

## 🔒 Security Notes

- No user data is collected, stored, or processed on external servers.
- Fully compliant with GDPR by design due to the client-side execution architecture.
- For optimal performance, a maximum file size of 50MB is recommended to prevent browser memory overload.

## 🤝 Contributing

Contributions are welcome! If you have a tool you'd like to add or an improvement in mind:
1. Fork the project.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

🔗Link a web site : https://quicktools-ss.netlify.app/

## 📄 License

Distributed under the MIT License.
