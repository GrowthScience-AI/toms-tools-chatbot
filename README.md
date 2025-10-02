# Toms Tools AI Chatbot

A modern, responsive chatbot interface powered by Anthropic's Claude AI, featuring custom branding and a clean, professional design.

## Features

- **Real-time Chat Interface**: Smooth messaging experience with typing indicators
- **Claude AI Integration**: Powered by Claude 3 Haiku for intelligent responses
- **Custom Branding**: Styled to match Toms Tools brand colors and logo
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Modern UI**: Built with React, Tailwind CSS, and shadcn/ui components

## Technology Stack

- **Frontend**: React 18 with Vite
- **Styling**: Tailwind CSS with custom color scheme
- **UI Components**: shadcn/ui for professional components
- **Icons**: Lucide React
- **API**: Anthropic Claude 3 Haiku

## Getting Started

### Prerequisites

- Node.js 18+ and pnpm
- Claude API key from Anthropic

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd toms-chatbot
```

2. Install dependencies:
```bash
pnpm install
```

3. Create a `.env` file in the root directory and add your Claude API key:
```bash
VITE_CLAUDE_API_KEY=your_claude_api_key_here
```

4. Start the development server:
```bash
pnpm run dev
```

5. Open [http://localhost:5173](http://localhost:5173) in your browser.

## Deployment

### Netlify Deployment

This project is configured for easy deployment on Netlify:

1. **Build Command**: `pnpm run build`
2. **Publish Directory**: `dist`
3. **Node Version**: 18+

### Environment Variables

For production deployment, set up the following environment variables:

- `VITE_CLAUDE_API_KEY`: Your Claude API key from Anthropic

## Project Structure

```
src/
├── assets/          # Static assets (logo, images)
├── components/      # Reusable UI components
│   └── ui/         # shadcn/ui components
├── App.jsx         # Main application component
├── App.css         # Custom styles and branding
├── main.jsx        # Application entry point
└── index.css       # Global styles
```

## Customization

### Branding

The application uses a custom color scheme based on the Toms Tools logo:

- **Primary Blue**: `#add0fe`
- **Secondary Blue**: `#aed1ff`
- **Accent Blue**: `#accffd`

Colors can be modified in `src/App.css` under the `:root` CSS variables.

### Logo

Replace `src/assets/logo.png` with your own logo. The recommended size is 256x154 pixels or similar aspect ratio.

## API Configuration

The chatbot is configured to use Anthropic's Claude 3 Haiku model with the following settings:

- **Max Tokens**: 1000
- **Model**: claude-3-haiku-20240307
- **System Prompt**: Configured as a helpful AI assistant for Toms Tools

## License

This project is licensed under the MIT License.

## Support

For questions or support, please contact the Toms Tools team.
