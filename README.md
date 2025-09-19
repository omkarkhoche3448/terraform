# Next.js + Terraform + Vercel Demo

This project demonstrates how to deploy a Next.js application to Vercel using Terraform for Infrastructure as Code (IaC).

## 🚀 What's Inside

- **Next.js 15.5.3** - React framework for production
- **Tailwind CSS v4** - Utility-first CSS framework
- **Terraform** - Infrastructure as Code tool
- **Vercel Provider** - Deploy to Vercel via Terraform

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or higher)
- [Terraform](https://www.terraform.io/downloads) (v1.0 or higher)
- [Git](https://git-scm.com/)
- [Vercel Account](https://vercel.com/) with API token

## 🛠️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/omkarkhoche3448/terraform.git
cd terraform
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Vercel API Token

1. Go to [Vercel Dashboard](https://vercel.com/account/tokens)
2. Create a new API token
3. Set the environment variable:

```powershell
# Windows PowerShell
$env:TF_VAR_vercel_api_token="your-vercel-api-token-here"

# Linux/Mac
export TF_VAR_vercel_api_token="your-vercel-api-token-here"
```

### 4. Deploy with Terraform

```bash
# Navigate to terraform directory
cd terraform

# Initialize Terraform
terraform init

# Preview changes
terraform plan

# Apply changes
terraform apply
```

Type `yes` when prompted to confirm the deployment.

## 🎯 Try the Demo

### Local Development

Run the Next.js development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Deployment

The project is automatically deployed to Vercel via Terraform. After running `terraform apply`, you'll get a live URL.

## 📁 Project Structure

```
terraform/
├── package.json          # Node.js dependencies
├── .gitignore            # Git ignore rules
├── terraform/            # Terraform configuration
│   ├── main.tf          # Main Terraform config
│   └── .terraform/      # Terraform working files
├── pages/               # Next.js pages (if exists)
├── components/          # React components (if exists)
└── README.md           # This file
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🌐 Terraform Resources

This project creates:

- **Vercel Project** - Connected to GitHub repository
- **Vercel Deployment** - Production deployment from local files

## 📚 Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Terraform Vercel Provider](https://registry.terraform.io/providers/vercel/vercel/latest/docs)
- [Vercel Documentation](https://vercel.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

## 🚨 Important Notes

- Never commit `.env` files or API tokens to version control
- The `terraform/` directory is gitignored for security
- Vercel deployments are managed through Terraform state

## 🔒 Security

- API tokens are handled via environment variables
- Terraform state files are excluded from version control
- Sensitive variables are marked as `sensitive = true`


This project is open source and available under the MIT License.

## 🆘 Troubleshooting

### Common Issues

1. **NEXT_NO_VERSION Error**
   - Ensure `package.json` exists in the root directory
   - Check that Next.js is in dependencies

2. **Terraform Init Fails**
   - Run `terraform init` from the `terraform/` directory
   - Check internet connection for provider download

3. **Deployment Fails**
   - Verify Vercel API token is set correctly
   - Ensure GitHub repository exists and is accessible

## 📞 Support

If you encounter any issues, please:
1. Check the troubleshooting section
2. Review Terraform and Vercel documentation
3. Open an issue on GitHub

---

**Happy coding! 🎉**
