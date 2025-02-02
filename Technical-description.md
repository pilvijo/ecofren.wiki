# Technical description for **Ecofren**

## 1. Overview

Ecofren is an online, sustainability-driven game where real-world eco-friendly actions impact an engaging virtual world. For this MVP, the system will leverage the following key technologies:  
- **Godot Engine** for game development  
- **Next.js** for the web frontend  
- **Supabase** for backend services and real-time data  
- **Arbitrum Stylus** for developing and deploying smart contracts  
- **ElizaOS** for creating AI agents that verify sustainable actions  
- **Autonome.fun** for deployment and hosting

The focus is to create a proof-of-concept that connects real-life eco actions with in-game rewards via blockchain and AI, providing a seamless and engaging user experience.

---

## 2. Tech Stack & Usage

### Game Engine: Godot
- **Role:** Core game logic, environment rendering, and gameplay mechanics  
- **Usage:** Build a 2D/3D interactive game world (including areas such as the Central Plaza and Innovation Hub) with customizable avatars, integrated gameplay challenges, and smooth transitions between zones.

### Frontend: Next.js
- **Role:** Develop a responsive web interface for user authentication, wallet connections, and marketplace interactions  
- **Usage:**  
  - Integrate with Supabase for authentication and real-time data updates  
  - Provide dynamic, server-side rendered pages for a seamless user experience  
  - Act as the bridge between players and the game’s backend services

### Backend: Supabase
- **Role:** Manage user data, game state, and transactional records  
- **Usage:**  
  - Utilize Supabase’s PostgreSQL database to store user profiles, inventory, and game progress  
  - Leverage built-in authentication, storage, and real-time capabilities to support dynamic in-game interactions

### Smart Contracts: Arbitrum Stylus
- **Role:** Develop and deploy smart contracts for on-chain asset ownership, consumption points, and transaction history  
- **Usage:**  
  - Write contracts in Arbitrum Stylus for minting in-game items and tracking eco-action rewards  
  - Deploy on the Arbitrum network to ensure low fees and fast confirmation times  
  - Integrate with the Next.js frontend via wallet libraries (e.g., Ethers.js) to handle transactions

### AI Agents: ElizaOS
- **Role:** Validate real-world eco-friendly actions through AI-powered assessment  
- **Usage:**  
  - Build AI microservices that analyze player submissions (e.g., images or activity data) to verify actions such as recycling or fitness challenges  
  - Use ElizaOS frameworks to develop intelligent agents that provide feedback and unlock in-game rewards upon successful verification

### Deployment: Autonome.fun
- **Role:** Host and deploy the integrated ecosystem  
- **Usage:**  
  - Deploy backend services, smart contracts, and the web frontend  
  - Utilize Autonome.fun’s hosting environment to streamline continuous integration and delivery across components

---

## 3. Architecture Overview

- **Godot Client:**  
  - Implements the core gameplay experience with interactive world scenes, character customization, and event-driven mechanics.
  - Connects to Supabase for user data and game state synchronization.

- **Next.js Frontend:**  
  - Provides landing pages, user dashboards, and a marketplace interface.
  - Interfaces with Supabase for authentication and real-time updates.
  - Manages wallet connections for blockchain transactions on Arbitrum.

- **Supabase Backend:**  
  - Manages structured data (user profiles, inventories, game progress) and real-time activity logs.
  - Serves as the central hub for data exchange between the game client and AI verification services.

- **Arbitrum Stylus Smart Contracts:**  
  - Handle minting, trading, and recording in-game eco-actions and asset transactions.
  - Integrate with the frontend for seamless user transactions.

- **ElizaOS AI Agent:**  
  - Processes and verifies player-submitted eco-actions.
  - Provides validated responses to the backend, triggering in-game rewards.

- **Deployment on Autonome.fun:**  
  - Consolidates hosting for the frontend, backend, and smart contracts ensuring integrated deployment and ease of scaling.

---

## 4. Development Stages & Timeline (2 Weeks)

### **Day 1-2: Planning & Environment Setup**
- **Project Kick-Off:**  
  - Define MVP features: avatar customization, eco-action submission, basic world navigation, and marketplace.
  - Map smart contract functions using Arbitrum Stylus (e.g., minting tokens, recording transactions).
- **Environment Setup:**  
  - Initialize Next.js and Godot project repositories.
  - Set up Supabase instance and integrate with local development.
  - Configure development pipelines for Autonome.fun deployment.

### **Day 3-5: Core Development – Game Client & Backend**
- **Godot Engine:**  
  - Develop core game scenes representing key areas (e.g., Central Plaza, Innovation Hub).
  - Implement character customization and basic navigation.
- **Next.js Frontend:**  
  - Create user authentication pages and dashboard.
  - Integrate wallet connection using Ethers.js.
- **Supabase:**  
  - Design and implement the database schema for user profiles, game state, and inventory.
  - Set up real-time subscriptions for dynamic updates.

### **Day 6-8: Smart Contract & AI Integration**
- **Smart Contracts with Arbitrum Stylus:**  
  - Develop and deploy initial smart contracts on a test network.
  - Implement functions for minting assets and recording eco-action rewards.
- **ElizaOS AI Agent:**  
  - Develop a prototype AI service to validate eco-friendly actions (e.g., image recognition for recycling).
  - Integrate the AI agent with the Supabase backend via API endpoints.

### **Day 9-11: Feature Enhancements & Integration**
- **Frontend & Game Client Integration:**  
  - Connect the Godot game client with Supabase for user data and game progression.
  - Ensure Next.js frontend communicates seamlessly with smart contracts for transaction handling.
- **Enhance AI Workflow:**  
  - Refine the AI agent’s response and incorporate feedback loops to unlock in-game rewards.
- **Testing & Debugging:**  
  - Perform unit and integration tests across game client, frontend, backend, smart contracts, and AI agent.

### **Day 12-14: Final Testing, QA & Deployment**
- **End-to-End Integration Testing:**  
  - Validate the complete user flow from account creation and wallet connection to eco-action verification and reward assignment.
- **Bug Fixes & UI Polish:**  
  - Finalize UI elements in Next.js and ensure smooth transitions within the Godot client.
- **Deployment on Autonome.fun:**  
  - Deploy all components (Next.js, Supabase backend, smart contracts, AI agent) to Autonome.fun.
  - Conduct a beta release for internal testing and feedback.

---

## 5. Implementation Details

### **Smart Contract Functions**
- **Minting & Trading:**  
  - Use Arbitrum Stylus to create contracts that mint in-game assets as tokens, reflecting eco-actions.
- **Transaction Logging:**  
  - Record transactions on the blockchain, ensuring transparency and traceability.

### **API Endpoints & Data Flow**
- **User & Game State Management:**  
  - Use Supabase RESTful APIs for authentication, profile management, and game state updates.
- **Eco-Action Submission:**  
  - Secure endpoints to upload eco-action proofs, processed by the ElizaOS AI agent.
- **Security & Data Integrity:**  
  - Use HTTPS, JWT authentication, and Supabase’s built-in security features to protect data.

### **CI/CD & Testing**
- **Continuous Integration:**  
  - Configure automated tests for Next.js, Godot, and smart contract components.
  - Use Autonome.fun’s CI/CD environment to streamline deployment and updates.