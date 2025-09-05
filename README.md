# 🗳️ Decentralized Voting Application

A modern, secure, and transparent voting application built with React.js and Solidity smart contracts. This application demonstrates the power of blockchain technology in creating tamper-proof voting systems.

![Voting App](https://img.shields.io/badge/Blockchain-Ethereum-blue) ![React](https://img.shields.io/badge/Frontend-React-blue) ![Solidity](https://img.shields.io/badge/Smart%20Contract-Solidity-green)

## ✨ Features

- 🔐 **Secure Voting**: Powered by Ethereum smart contracts
- 🎨 **Modern UI**: Beautiful, responsive design with glassmorphism effects
- ⏰ **Time-based Voting**: Automatic voting period management
- 🚫 **One Vote Per Address**: Prevents double voting
- 📊 **Real-time Results**: Live candidate vote counts
- 🔗 **MetaMask Integration**: Easy wallet connection
- 📱 **Mobile Responsive**: Works on all devices

## 🏗️ Architecture

- **Frontend**: React.js with modern CSS styling
- **Smart Contract**: Solidity (^0.8.0)
- **Blockchain**: Ethereum (compatible with any EVM chain)
- **Development**: Hardhat framework
- **Wallet**: MetaMask integration

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MetaMask browser extension
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Taparup/decentralized-voting-app.git
   cd decentralized-voting-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit the `.env` file with your configuration:
   ```env
   API_URL=https://your-blockchain-rpc-url
   PRIVATE_KEY=your-private-key-without-0x-prefix
   CONTRACT_ADDRESS=0xYourDeployedContractAddress
   ```

### 🛠️ Smart Contract Deployment

#### Option 1: Local Development (Recommended for testing)

1. **Start local Hardhat node**
   ```bash
   npm run node
   ```

2. **Deploy to local network**
   ```bash
   npm run deploy
   ```

3. **Copy the contract address** from the terminal output and update your `.env` file

#### Option 2: Deploy to Testnet/Mainnet

1. **Compile contracts**
   ```bash
   npm run compile
   ```

2. **Deploy to your chosen network**
   ```bash
   npm run deploy:volta
   ```

3. **Update contract address** in your `.env` file

### 🎯 Running the Application

1. **Start the React development server**
   ```bash
   npm start
   ```

2. **Open your browser** and navigate to `http://localhost:3000`

3. **Connect MetaMask** and ensure you're on the correct network

## 📋 Usage Guide

### For Voters

1. **Connect Wallet**: Click "Connect MetaMask" and approve the connection
2. **View Candidates**: See all available candidates and their current vote counts
3. **Cast Vote**: Enter the candidate index number and click "Vote"
4. **Confirm Transaction**: Approve the transaction in MetaMask
5. **View Results**: See updated vote counts after your vote

### For Administrators

- **Add Candidates**: Use the `addCandidate` function in the smart contract
- **Monitor Voting**: Track real-time vote counts and remaining time
- **End Voting**: Voting automatically ends after the specified duration

## 🔧 Smart Contract Details

### Key Functions

- `vote(uint256 _candidateIndex)`: Cast a vote for a candidate
- `getAllVotesOfCandiates()`: Get all candidates and their vote counts
- `getVotingStatus()`: Check if voting is currently active
- `getRemainingTime()`: Get time remaining in the voting period
- `addCandidate(string _name)`: Add a new candidate (owner only)

### Security Features

- ✅ One vote per address
- ✅ Time-based voting periods
- ✅ Owner-only candidate management
- ✅ Transparent vote counting

## 🎨 Customization

### Adding New Candidates

Edit the `scripts/deploy.js` file to modify the initial candidates:

```javascript
const Voting_ = await Voting.deploy(["Candidate1", "Candidate2", "Candidate3", "Candidate4"], 90);
```

### Styling

The application uses modern CSS with:
- Glassmorphism effects
- Gradient backgrounds
- Responsive design
- Smooth animations

Modify `src/App.css` to customize the appearance.

## 🧪 Testing

Run the test suite:

```bash
npm test
```

## 📦 Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## 🌐 Deployment

### Frontend Deployment

Deploy the built application to platforms like:
- Vercel
- Netlify
- GitHub Pages
- AWS S3

### Smart Contract Deployment

Deploy to networks like:
- Ethereum Mainnet
- Polygon
- BSC
- Arbitrum
- Any EVM-compatible chain

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Troubleshooting

### Common Issues

**MetaMask Connection Failed**
- Ensure MetaMask is installed and unlocked
- Check that you're on the correct network
- Refresh the page and try again

**Transaction Failed**
- Ensure you have enough ETH for gas fees
- Check that the voting period is still active
- Verify you haven't already voted

**Contract Not Found**
- Ensure the contract is deployed
- Check the contract address in your `.env` file
- Verify you're on the correct network

### Getting Help

- 📖 Check the [documentation](docs/)
- 🐛 Report bugs via [GitHub Issues](https://github.com/Taparup/decentralized-voting-app/issues)
- 💬 Join our [Discord community](https://discord.gg/community)

## 🙏 Acknowledgments

- [Hardhat](https://hardhat.org/) for the development framework
- [Ethers.js](https://docs.ethers.io/) for blockchain interaction
- [React](https://reactjs.org/) for the frontend framework
- [MetaMask](https://metamask.io/) for wallet integration

---

**Made with ❤️ for the decentralized future**
