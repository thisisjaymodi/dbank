# DBank - Decentralized Banking Application

A Web3 banking application built on the Internet Computer Protocol (ICP) that allows users to manage their funds with compound interest functionality. This project demonstrates the integration of Motoko smart contracts with a modern JavaScript frontend.

## 🌟 Features

- **Deposit Funds**: Add money to your account through the topUp function
- **Withdraw Funds**: Safely withdraw money with balance validation
- **Compound Interest**: Automatically calculate interest at 1% rate based on time elapsed
- **Real-time Balance**: Query your current balance instantly
- **Persistent Storage**: All data is stored on-chain using Internet Computer canisters

## 🛠️ Tech Stack

### Backend
- **Motoko**: Smart contract programming language for Internet Computer
- **DFX**: DFINITY Canister SDK for local development and deployment
- **Internet Computer**: Decentralized blockchain platform

### Frontend
- **JavaScript/HTML/CSS**: Core web technologies
- **Webpack**: Module bundler and build tool
- **Internet Computer Agent**: JavaScript library for canister interaction

## 📁 Project Structure

```
dbank/
├── src/
│   ├── dbank/
│   │   └── main.mo              # Motoko smart contract (backend logic)
│   ├── dbank_assets/
│   │   ├── assets/              # Static assets (images, styles)
│   │   └── src/
│   │       ├── index.html       # Frontend HTML
│   │       └── index.js         # Frontend JavaScript
│   └── declarations/            # Auto-generated TypeScript/JS declarations
├── dfx.json                     # DFX configuration file
├── package.json                 # NPM dependencies and scripts
├── webpack.config.js            # Webpack build configuration
└── README.md                    # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Before running this project, make sure you have the following installed:

- **Node.js** (v12 or higher)
- **npm** (comes with Node.js)
- **DFX** (DFINITY Canister SDK)

#### Install DFX

```bash
sh -ci "$(curl -fsSL https://internetcomputer.org/install.sh)"
```

Verify installation:

```bash
dfx --version
```

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/thisisjaymodi/dbank.git
cd dbank
```

2. **Install dependencies**

```bash
npm install
```

### Running the Project

#### 1. Start the Internet Computer local network

```bash
dfx start --clean
```

The `--clean` flag removes any existing canister state for a fresh start.

> **Note**: Keep this terminal window open. The local network needs to run in the background.

#### 2. Deploy the canisters (In a new terminal)

```bash
dfx deploy
```

This command:
- Compiles the Motoko backend code
- Creates canisters on the local network
- Deploys both backend and frontend canisters
- Generates JavaScript declarations for frontend integration

#### 3. Start the development server

```bash
npm start
```

This starts the Webpack development server. Your application will be available at:

```
http://localhost:8080
```

## 📖 Smart Contract Functions

The DBank canister exposes the following public functions:

### `topUp(amount: Float)`
Adds the specified amount to the current balance.

```motoko
public func topUp(amount: Float) {
  currentValue += amount;
}
```

### `withdraw(amount: Float)`
Withdraws the specified amount if sufficient balance exists.

```motoko
public func withdraw(amount: Float) {
  let tempValue: Float = currentValue - amount;
  if (tempValue >= 0) {
    currentValue -= amount;
  } else {
    // Error: Amount too large
  }
}
```

### `checkBalance(): async Float`
Returns the current account balance.

```motoko
public query func checkBalance(): async Float {
  return currentValue;
}
```

### `compound()`
Calculates and applies compound interest (1% rate) based on time elapsed since the last compound.

```motoko
public func compound() {
  let currentTime = Time.now();
  let timeElapsedNS = currentTime - startTime;
  let timeElapsedS = timeElapsedNS / 1000000000;
  currentValue += currentValue * (1.01 ** Float.fromInt(timeElapsedS));
  startTime := currentTime;
}
```

## 🔧 Development Commands

```bash
# Start local Internet Computer network
dfx start --clean

# Deploy canisters to local network
dfx deploy

# Build frontend assets
npm run build

# Start development server with hot reload
npm start

# Run prebuild script (copy types)
npm run prebuild

# Stop the local network
dfx stop
```

## 🌐 Deploying to Mainnet

To deploy your dApp to the Internet Computer mainnet:

1. **Create a cycles wallet** (IC's "gas" equivalent)

```bash
dfx identity get-principal
dfx ledger account-id
```

2. **Deploy to mainnet**

```bash
dfx deploy --network ic
```

3. **Access your dApp**

After deployment, your canister will be available at:
```
https://<canister-id>.ic0.app
```

## 🧪 Testing

You can interact with your canister using the command line:

```bash
# Check balance
dfx canister call dbank checkBalance

# Add funds
dfx canister call dbank topUp '(100.0)'

# Withdraw funds
dfx canister call dbank withdraw '(50.0)'

# Apply compound interest
dfx canister call dbank compound
```

## 📚 Learn More

- [Internet Computer Documentation](https://internetcomputer.org/docs/current/developer-docs/)
- [Motoko Programming Language](https://internetcomputer.org/docs/current/motoko/main/motoko/)
- [DFX Command Reference](https://internetcomputer.org/docs/current/references/cli-reference/)
- [Internet Computer SDK](https://github.com/dfinity/sdk)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is part of a learning exercise for Web3 development on the Internet Computer.

## 👤 Author

**Jay Modi**
- GitHub: [@thisisjaymodi](https://github.com/thisisjaymodi)

## ⭐ Show Your Support

Give a ⭐️ if this project helped you learn about Web3 and Internet Computer development!

---

**Happy Coding! 🚀**
