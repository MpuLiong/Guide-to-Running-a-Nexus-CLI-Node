# Complete Guide to Running a Nexus CLI Node

## 🌍 About Nexus Network

**Nexus** is a global distributed prover network that powers **Verifiable Computation**.
By running a node, you contribute to building the **Verifiable Internet** and may earn **NEX Points**.

### 🎯 Proving Modes

1. **Link to Nexus Account (Recommended)**

   * Create an account at [app.nexus.xyz](https://app.nexus.xyz)
   * Follow instructions to link your account
   * Your contributions will generate **NEX Points**
   * Track your progress on the leaderboard
   * Manage all your nodes in one place

2. **Anonymous Proving**

   * Start proving immediately, no registration required
   * ⚠️ **NEX Points will not be recorded**
   * Useful for testing or learning how the system works



## ⚙️ 1. System Preparation

### Recommended Specs

* OS: Ubuntu 20.04/22.04 or Debian 12
* CPU: 4+ vCPUs
* RAM: 8 GB+
* Storage: 50 GB SSD/NVMe

### Install Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl iptables build-essential git wget lz4 jq make gcc nano automake autoconf tmux htop nvme-cli pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip protobuf-compiler screen -y
```

### Install Rust

```bash
curl https://sh.rustup.rs -sSf | sh
source $HOME/.cargo/env
rustup update
```

Run inside a `screen` session to keep it alive:

```bash
screen -S nexus
```


## ⚡ 2. Install Nexus CLI

### Method 1 — Precompiled Binary (Recommended)

```bash
curl https://cli.nexus.xyz/ | sh
```

This will:

* Download the latest Nexus CLI binary
* Ask you to accept the **Terms of Use**
* Start the CLI in interactive mode

Update PATH:

```bash
source /root/.bashrc
```

Check CLI version (optional):

```bash
nexus-cli --help
```


## 🚀 3. Running the Node

Get your **Node ID** from: [https://app.nexus.xyz/nodes](https://app.nexus.xyz/nodes)

Start the node:

```bash
nexus-cli start --node-id <YOUR_NODE_ID>
```


## ⚙️ 4. Adaptive Task Difficulty (Optional)

The Nexus CLI features an **adaptive difficulty system** that adjusts workload automatically based on your node’s performance.

You can also **override difficulty manually** with the `--max-difficulty` flag.

### Examples

* **For low-resource systems:**

```bash
nexus-cli start --max-difficulty small
nexus-cli start --max-difficulty small_medium
```

* **For powerful hardware (8+ cores, 16+ GB RAM):**

```bash
nexus-cli start --max-difficulty medium
nexus-cli start --max-difficulty large
nexus-cli start --max-difficulty extra_large
nexus-cli start --max-difficulty extra_large_5
```

### Difficulty Guidelines

| Difficulty      | Use Case                                  |
| --------------- | ----------------------------------------- |
| small           | Default, starting tasks                   |
| small_medium    | Building reputation                       |
| medium / large  | Standard desktop/laptop                   |
| extra_large 1–5 | High-performance servers, maximum rewards |

ℹ️ Run:

```bash
nexus-cli start --help
```

to see all available options.


## 🎉 5. Done!

If your node is running correctly, you can check it here:
👉 [https://app.nexus.xyz/nodes](https://app.nexus.xyz/nodes)
