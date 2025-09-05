# IDO Platform - Ethereum Token Launchpad

A comprehensive Initial DEX Offering (IDO) platform built on Ethereum that enables projects to launch their tokens through a secure, whitelisted crowdfunding mechanism. This platform allows projects to raise ETH in exchange for their ERC-20 tokens with built-in access control, pool management, and automated token distribution.

## 🚀 Features

### Core Functionality
- **Pool Management**: Create and manage fundraising pools with configurable hard caps, soft caps, and timeframes
- **Whitelist System**: Secure access control ensuring only approved participants can invest
- **Token Distribution**: Automated ERC-20 token distribution based on investment amounts
- **Role-Based Access**: Multi-level permission system with admin and pool owner roles
- **Refund Mechanism**: Secure token claiming system for participants
- **Real-time Tracking**: Complete visibility into pool status, participants, and raised funds

### Security Features
- **OpenZeppelin Integration**: Built on battle-tested security libraries
- **Access Control**: Role-based permissions with granular control
- **Pausable Contracts**: Emergency stop functionality for security
- **Input Validation**: Comprehensive validation for all user inputs
- **Reentrancy Protection**: Secure against common attack vectors

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Git
- Ethereum wallet (MetaMask recommended)
- Hardhat development environment

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/Atomic-swap-eth-erc20.git
   cd Atomic-swap-eth-erc20
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:
   ```env
   NETWORK_GATEWAY_API=your_ethereum_rpc_url
   POOL_OWNER_PRIMARY_KEY=your_private_key
   DEPLOYER_PRIMARY_KEY=your_deployer_private_key
   RAISED_WEI_RECEIVER_PRIMARY_KEY=your_receiver_private_key
   RAISED_WEI_RECEIVER_ADDRESS=your_receiver_address
   ```

## 🏗️ Smart Contract Architecture

### Core Contracts

#### `IDO.sol` - Main Contract
The central contract managing the entire IDO process:
- Pool creation and management
- Role-based access control
- Whitelist management
- Token distribution coordination

#### `Pool.sol` - Pool Management
Handles individual fundraising pools:
- Investment tracking
- Participant management
- Pool status updates
- Fund collection

#### `ProjectToken.sol` - ERC-20 Token
Standard ERC-20 token implementation for project tokens:
- Mintable tokens
- Transfer functionality
- Balance tracking

#### `Whitelist.sol` - Access Control
Manages participant whitelisting:
- Address validation
- Whitelist management
- Access verification

#### `Validations.sol` - Input Validation
Utility library for input validation:
- Address validation
- Zero address checks

### Interface Definitions

#### `IPool.sol` - Pool Interface
Defines the structure and methods for pool operations:
- Pool models and data structures
- Status enums
- Method signatures

## 🚀 Usage

### Development

1. **Start local blockchain**
   ```bash
   npm run node
   ```

2. **Deploy contracts locally**
   ```bash
   npm run deployLocal
   ```

3. **Run tests**
   ```bash
   npm test
   ```

4. **Run tests with events**
   ```bash
   npm run testWithEvents
   ```

### Deployment

1. **Deploy to testnet**
   ```bash
   npm run deployTestNet
   ```

2. **Deploy to mainnet**
   ```bash
   npx hardhat deploy --network mainnet
   ```

## 📊 Pool Lifecycle

### 1. Pool Creation
- Pool owner creates a new fundraising pool
- Sets hard cap, soft cap, start/end times
- Initial status: `Upcoming`

### 2. IDO Configuration
- Add project token details
- Set exchange rates and pricing
- Configure allocation limits

### 3. Whitelist Management
- Add approved participants
- Manage access permissions

### 4. Fundraising Phase
- Pool status: `Ongoing`
- Whitelisted users can invest ETH
- Real-time tracking of raised funds

### 5. Token Distribution
- Pool status: `Finished`
- Participants claim their tokens
- One-time claim per participant

## 🧪 Testing

The project includes comprehensive test coverage:

```bash
# Run all tests
npm test

# Run tests with detailed logs
npm run testWithEvents

# Lint Solidity code
npm run solhint

# Format Solidity code
npm run prettier:solidity
```

### Test Coverage
- Pool creation and management
- Whitelist functionality
- Investment and refund processes
- Access control validation
- Edge cases and error handling

## 🔧 Configuration

### Hardhat Configuration
The project uses Hardhat for development and deployment:

- **Solidity Version**: 0.8.0
- **Optimizer**: Enabled (200 runs)
- **Networks**: Local, Rinkeby (commented), Mainnet ready
- **Plugins**: Ethers, Waffle, Solhint, Prettier

### TypeScript Support
- Full TypeScript configuration
- Type definitions for all dependencies
- Compile-time error checking

## 📁 Project Structure

```
├── contracts/           # Smart contracts
│   ├── IDO.sol         # Main IDO contract
│   ├── Pool.sol        # Pool management
│   ├── ProjectToken.sol # ERC-20 token
│   ├── Whitelist.sol   # Access control
│   ├── Validations.sol # Input validation
│   └── IPool.sol       # Pool interface
├── scripts/            # Deployment scripts
│   └── deploy.ts       # Main deployment script
├── test/              # Test files
│   └── ido.ts         # Comprehensive test suite
├── helpers/           # Utility functions
│   └── bigNumber.ts   # BigNumber utilities
├── hardhat.config.ts  # Hardhat configuration
├── package.json       # Dependencies and scripts
└── tsconfig.json      # TypeScript configuration
```

## 🔒 Security Considerations

- **Access Control**: Multi-level role-based permissions
- **Input Validation**: Comprehensive validation for all inputs
- **Reentrancy Protection**: Secure against reentrancy attacks
- **Integer Overflow**: SafeMath operations (Solidity 0.8.0+)
- **Emergency Stops**: Pausable functionality for emergencies

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style
- Follow Solidity style guide
- Use Prettier for formatting
- Run Solhint for linting
- Write comprehensive tests

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Milad Mehdizade**
- Email: milad.mehdizade1394@gmail.com
- GitHub: [@miladmehdizade](https://github.com/miladmehdizade)

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/your-username/Atomic-swap-eth-erc20/issues) page
2. Create a new issue with detailed information
3. Contact the maintainer directly

## 🔮 Roadmap

- [ ] Multi-token support
- [ ] Advanced analytics dashboard
- [ ] Integration with DEX aggregators
- [ ] Mobile app support
- [ ] Cross-chain compatibility
- [ ] Automated KYC integration

---

**⚠️ Disclaimer**: This software is provided for educational and development purposes. Always conduct thorough testing and security audits before deploying to mainnet. The authors are not responsible for any financial losses.
