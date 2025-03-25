# News Feed Project

## Prerequisites

- Chromia CLI
- Node.js and npm
- Git

## Project structure

- frontend/     - Client-side application with transfer and account creation example
- rell/         - Blockchain side


## Setup and installation

### 1. Blockchain setup

Navigate to the `rell` directory and follow these steps:

```bash
cd rell
```

```bash
chr install
```

### 2. Generate keys

Generate admin keypair using Chromia CLI:

```bash
chr keygen --file admin_keypair
```

**Important**: Never store private keys in the repository. For more information about key management, refer to:

- [Key pair management documentation](https://docs.chromia.com/cli/key-pair-management)
- [Keygen command documentation](https://docs.chromia.com/cli/commands/keygen)

### 3. Configure admin public key

Add the generated admin public key to `chromia.yml` in the `admin_pubkey` field.

### 4. Run tests

Verify the blockchain code by running tests:

```bash
chr test
```

### 5. Start local node

Start a local Chromia node:

```bash
chr node start
```

Take note of the blockchain RID from the output:

```
Blockchain has been started: ValidatorBlockchainProcess:RUNNING, blockchain RID: [YOUR_BLOCKCHAIN_RID]
```


### 6. Frontend setup

In another terminal navigate to the frontend project:
```bash
cd ../frontend
```

Setup the client application:

```bash
npm install
```

### 7. Configure client

Rename `.env.example` into `.env` file.

### 8. Run the client

Start the client application:

```bash
npm run dev
```

## Troubleshooting

If you encounter any issues:

1. Ensure all prerequisites are installed correctly
2. Check that the node is running before starting the client


## Additional resources

- [Chromia documentation](https://docs.chromia.com/)
- [Chromia learn platform](https://learn.chromia.com/)
