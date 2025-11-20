# Avatar Generator

A customizable avatar generator with a clean, modern interface inspired by CAL.com's design aesthetic. Create your personal profile picture with a variety of face shapes, hairstyles, eyes, mouths, accessories, outfits, and backgrounds.

## Features

- 🧑 **8 Face options** - Choose from different face shapes
- 💇 **32 Hair styles** - Select from various hairstyles
- 👁️ **6 Eyes** - Customize the look with different eye styles
- 👄 **11 Mouth** - Add personality with various mouth expressions
- 👓 **18 Accessories** - Enhance your avatar with glasses, earrings, and more
- 👕 **25 Outfits** - Dress your avatar with different clothing options
- 🎨 **Backgrounds** - Set custom background colors with 10 preset options
- 💾 **Export as PNG or SVG** - Download your creation in your preferred format
- 🔄 **Randomize** - Generate random avatars with one click (excludes background)
- 🔲 **Shape Options** - Choose between circle or square avatar shapes
- 🌗 **Dark/Light mode** - Switch between themes for comfortable editing
- ❌ **Remove Items** - Easily remove selected avatar parts

## Getting Started

### Requirements

This project requires [pnpm](https://pnpm.io) as the package manager.

```bash
# Install pnpm if you don't have it yet
npm install -g pnpm

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

This project uses pnpm for faster dependency management.

## Development

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm start` - Start production server
- `pnpm lint` - Run linter with Biome
- `pnpm format` - Format code with Biome

Visit `http://localhost:3000` in your browser to start creating your avatar.

## Project Structure

```
avatar-generator/
├── app/
│   ├── components/       # React components
│   │   ├── AppMain.tsx
│   │   ├── AppHeader.tsx
│   │   ├── AvatarCard.tsx
│   │   ├── AvatarEditorContent.tsx
│   │   ├── AvatarPreview.tsx
│   │   ├── CategoryTabs.tsx
│   │   └── ItemSelector.tsx
│   ├── context/          # React context for state management
│   │   └── AvatarContext.tsx
│   ├── hooks/            # Custom React hooks
│   │   └── useAvatarExport.ts
│   ├── lib/              # Utility libraries
│   │   └── image-export.ts
│   ├── types/            # TypeScript type definitions
│   │   └── index.ts
│   ├── utils/            # Utility functions
│   │   └── cn.ts
│   ├── globals.css       # Global styles
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Home page
├── components/ui/        # shadcn/ui components
│   ├── button.tsx
│   ├── card.tsx
│   ├── input.tsx
│   ├── slider.tsx
│   └── tabs.tsx
├── public/
│   └── avatar-parts/     # SVG assets for avatars
│       ├── face/
│       ├── hair/
│       ├── eyes/
│       ├── mouth/
│       ├── accessories/
│       ├── outfit/
│       └── background/
└── generate-index.js     # Script to generate index.json files
```

## Built With

- **Next.js 16** - React framework with App Router
- **React 19** - UI library
- **TypeScript 5** - Type safety
- **Tailwind CSS 4** - Utility-first CSS framework
- **shadcn/ui** - Re-usable component library
- **Lucide React** - Beautiful icon library
- **html-to-image** - Export avatars as images
- **Biome** - Fast linter and formatter
- **pnpm** - Fast, disk space efficient package manager

## UI Components

The project uses shadcn/ui components:
- Button
- Card (CardContent, CardFooter)
- Tabs (TabsList, TabsTrigger, TabsContent)
- Input
- Slider

## How It Works

1. **Select Category**: Choose from Face, Hair, Eyes, Mouth, Accessories, Outfit, or Background
2. **Pick Elements**: Click on any item to apply it to your avatar
3. **Customize**: Change shape (circle/square) and background color
4. **Randomize**: Generate a random combination with one click
5. **Export**: Download your avatar as PNG or SVG

The app automatically selects the first face when you load the page to get you started quickly.

## Credits

Special thanks to [DrawKit](https://www.drawkit.com/illustrations/notion-style-avatar-creator) for the amazing illustrations.


## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## License

This project is open-source and available under the MIT License.
