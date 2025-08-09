[项目名称]（Side Project）   2025.06 – 2025.07  
技术栈：Solidity, Hardhat, TypeScript, Ethers.js, React  
• 项目简介：基于自动做市商（AMM）原理实现了一个简化版 AMM Pool，用于模拟去中心化交易机制。  
• 核心功能：
  – Factory 部署 & Pair 创建：支持任意 ERC-20 代币配对。  
  – Swap 逻辑：按 x*y=k 原理计算兑换率，实时更新流动性池储备。  
  – 集中流动性（CLMM）扩展：允许用户设置集中区间，提升资本效率。  
• 亮点成果：
  – 完成 100% 单元测试覆盖，用 Hardhat 测试用例验证 Swap、Mint、Burn 三条主流程。  
  – 前端展示：使用 React+Ethers.js 实现交互界面，并部署到 GitHub Pages。  
  – 学习收获：深入理解 AMM 数学模型、Solidity 安全模式（重入保护、整数溢出防御）。  
• 代码仓库：github.com/YourName/amm-clmmpool-demo