# yfinance 项目深度解析（四）：实战应用案例与最佳实践

## 引言

经过前三篇的深入分析，我们已经全面了解了 yfinance 的架构设计、API 实现和数据处理机制。本文将通过一系列实战案例，展示如何在实际项目中应用 yfinance 解决各种金融数据分析和量化投资问题。

## 实战案例概览

### 案例分类
1. **基础数据分析**：股价分析、技术指标计算
2. **量化策略**：动量策略、均值回归、配对交易
3. **风险管理**：VaR计算、投资组合优化
4. **基本面分析**：财务分析、估值模型
5. **实时监控**：价格提醒、异常检测

## 环境准备

### 安装依赖

```python
import yfinance as yf
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from datetime import datetime, timedelta
import warnings
warnings.filterwarnings('ignore')

# 设置中文字体
plt.rcParams['font.sans-serif'] = ['SimHei', 'Arial Unicode MS']
plt.rcParams['axes.unicode_minus'] = False

# 设置图表样式
plt.style.use('seaborn-v0_8')
sns.set_palette("husl")
```

## 案例一：股票技术分析系统

### 1.1 多维度技术指标分析

```python
class TechnicalAnalyzer:
    """
    技术分析工具类
    """

    def __init__(self, ticker):
        self.ticker = yf.Ticker(ticker)
        self.data = None

    def fetch_data(self, period='1y', interval='1d'):
        """获取历史数据"""
        self.data = self.ticker.history(period=period, interval=interval)
        return self.data

    def calculate_ma(self, periods=[5, 10, 20, 50, 200]):
        """计算移动平均线"""
        if self.data is None:
            raise ValueError("请先获取数据")

        for period in periods:
            self.data[f'MA{period}'] = self.data['Close'].rolling(window=period).mean()

        return self.data

    def calculate_rsi(self, period=14):
        """计算RSI指标"""
        if self.data is None:
            raise ValueError("请先获取数据")

        delta = self.data['Close'].diff()
        gain = (delta.where(delta > 0, 0)).rolling(window=period).mean()
        loss = (-delta.where(delta < 0, 0)).rolling(window=period).mean()

        rs = gain / loss
        self.data['RSI'] = 100 - (100 / (1 + rs))

        return self.data

    def calculate_macd(self, fast=12, slow=26, signal=9):
        """计算MACD指标"""
        if self.data is None:
            raise ValueError("请先获取数据")

        exp1 = self.data['Close'].ewm(span=fast).mean()
        exp2 = self.data['Close'].ewm(span=slow).mean()
        self.data['MACD'] = exp1 - exp2
        self.data['Signal'] = self.data['MACD'].ewm(span=signal).mean()
        self.data['Histogram'] = self.data['MACD'] - self.data['Signal']

        return self.data

    def calculate_bollinger_bands(self, period=20, std_dev=2):
        """计算布林带"""
        if self.data is None:
            raise ValueError("请先获取数据")

        self.data['BB_Middle'] = self.data['Close'].rolling(window=period).mean()
        self.data['BB_Upper'] = self.data['BB_Middle'] + (self.data['Close'].rolling(window=period).std() * std_dev)
        self.data['BB_Lower'] = self.data['BB_Middle'] - (self.data['Close'].rolling(window=period).std() * std_dev)

        return self.data

    def generate_signals(self):
        """生成交易信号"""
        if self.data is None:
            raise ValueError("请先获取数据")

        signals = pd.DataFrame(index=self.data.index)

        # MA信号
        signals['MA_Signal'] = 0
        signals.loc[self.data['MA20'] > self.data['MA50'], 'MA_Signal'] = 1
        signals.loc[self.data['MA20'] < self.data['MA50'], 'MA_Signal'] = -1

        # RSI信号
        signals['RSI_Signal'] = 0
        signals.loc[self.data['RSI'] < 30, 'RSI_Signal'] = 1  # 超卖
        signals.loc[self.data['RSI'] > 70, 'RSI_Signal'] = -1  # 超买

        # MACD信号
        signals['MACD_Signal'] = 0
        signals.loc[self.data['MACD'] > self.data['Signal'], 'MACD_Signal'] = 1
        signals.loc[self.data['MACD'] < self.data['Signal'], 'MACD_Signal'] = -1

        # 综合信号
        signals['Combined_Signal'] = signals[['MA_Signal', 'RSI_Signal', 'MACD_Signal']].sum(axis=1)

        return signals

    def plot_analysis(self):
        """绘制技术分析图表"""
        if self.data is None:
            raise ValueError("请先获取数据并计算指标")

        fig, axes = plt.subplots(3, 1, figsize=(15, 12))

        # 价格和移动平均线
        axes[0].plot(self.data.index, self.data['Close'], label='收盘价', linewidth=2)
        axes[0].plot(self.data.index, self.data['MA20'], label='MA20', alpha=0.7)
        axes[0].plot(self.data.index, self.data['MA50'], label='MA50', alpha=0.7)
        axes[0].fill_between(self.data.index, self.data['BB_Upper'], self.data['BB_Lower'],
                            alpha=0.1, color='gray', label='布林带')
        axes[0].set_title(f'{self.ticker.ticker} 价格走势与技术指标')
        axes[0].legend()
        axes[0].grid(True, alpha=0.3)

        # RSI
        axes[1].plot(self.data.index, self.data['RSI'], label='RSI', color='orange')
        axes[1].axhline(y=70, color='red', linestyle='--', alpha=0.7, label='超买线')
        axes[1].axhline(y=30, color='green', linestyle='--', alpha=0.7, label='超卖线')
        axes[1].set_title('RSI 指标')
        axes[1].legend()
        axes[1].grid(True, alpha=0.3)

        # MACD
        axes[2].plot(self.data.index, self.data['MACD'], label='MACD', color='blue')
        axes[2].plot(self.data.index, self.data['Signal'], label='Signal', color='red')
        axes[2].bar(self.data.index, self.data['Histogram'], label='Histogram', alpha=0.3)
        axes[2].set_title('MACD 指标')
        axes[2].legend()
        axes[2].grid(True, alpha=0.3)

        plt.tight_layout()
        plt.show()

# 使用示例
analyzer = TechnicalAnalyzer('AAPL')
analyzer.fetch_data(period='1y')
analyzer.calculate_ma()
analyzer.calculate_rsi()
analyzer.calculate_macd()
analyzer.calculate_bollinger_bands()
signals = analyzer.generate_signals()
analyzer.plot_analysis()
```

## 案例二：量化策略回测系统

### 2.1 动量策略回测

```python
class MomentumStrategy:
    """
    动量策略回测系统
    """

    def __init__(self, tickers, lookback_period=12, rebalance_period=1):
        self.tickers = tickers
        self.lookback_period = lookback_period  # 回看期（月）
        self.rebalance_period = rebalance_period  # 再平衡期（月）
        self.data = None
        self.returns = None
        self.portfolio_value = None

    def fetch_data(self, start_date, end_date):
        """获取股票数据"""
        self.data = yf.download(self.tickers, start=start_date, end=end_date)['Adj Close']
        self.returns = self.data.pct_change().dropna()
        return self.data

    def calculate_momentum_scores(self, date):
        """计算动量分数"""
        if date not in self.data.index:
            return None

        # 获取回看期数据
        lookback_end = date
        lookback_start = date - pd.DateOffset(months=self.lookback_period)

        if lookback_start < self.data.index[0]:
            return None

        # 计算动量分数（年化收益率）
        momentum_scores = {}
        for ticker in self.tickers:
            if ticker in self.data.columns:
                period_data = self.data.loc[lookback_start:lookback_end, ticker]
                if len(period_data) > 0:
                    total_return = (period_data.iloc[-1] / period_data.iloc[0]) - 1
                    annualized_return = (1 + total_return) ** (12 / self.lookback_period) - 1
                    momentum_scores[ticker] = annualized_return

        return momentum_scores

    def select_top_stocks(self, momentum_scores, top_n=5):
        """选择动量最强的股票"""
        if not momentum_scores:
            return []

        # 排序并选择前N名
        sorted_stocks = sorted(momentum_scores.items(), key=lambda x: x[1], reverse=True)
        return [stock[0] for stock in sorted_stocks[:top_n]]

    def backtest(self, initial_capital=100000, top_n=5):
        """策略回测"""
        if self.data is None:
            raise ValueError("请先获取数据")

        # 创建投资组合
        portfolio = pd.DataFrame(index=self.data.index, columns=self.tickers)
        portfolio_value = pd.Series(index=self.data.index, dtype=float)
        portfolio_value.iloc[0] = initial_capital

        current_holdings = []
        current_weights = {}

        # 按月进行再平衡
        for i, date in enumerate(self.data.index):
            if i % (21 * self.rebalance_period) == 0:  # 假设每月21个交易日
                # 计算动量分数
                momentum_scores = self.calculate_momentum_scores(date)

                if momentum_scores:
                    # 选择股票
                    new_holdings = self.select_top_stocks(momentum_scores, top_n)

                    # 更新权重
                    current_holdings = new_holdings
                    current_weights = {stock: 1/len(new_holdings) for stock in new_holdings}

            # 计算当日投资组合价值
            if current_holdings and i > 0:
                daily_returns = 0
                for stock in current_holdings:
                    if stock in self.returns.columns:
                        weight = current_weights.get(stock, 0)
                        daily_returns += weight * self.returns.loc[date, stock]

                portfolio_value.iloc[i] = portfolio_value.iloc[i-1] * (1 + daily_returns)
            else:
                if i > 0:
                    portfolio_value.iloc[i] = portfolio_value.iloc[i-1]

            # 记录持仓
            for stock in self.tickers:
                portfolio.loc[date, stock] = 1 if stock in current_holdings else 0

        self.portfolio_value = portfolio_value
        return portfolio, portfolio_value

    def calculate_performance_metrics(self, benchmark_data=None):
        """计算性能指标"""
        if self.portfolio_value is None:
            raise ValueError("请先进行回测")

        # 计算收益率
        portfolio_returns = self.portfolio_value.pct_change().dropna()

        # 计算性能指标
        metrics = {}

        # 总收益率
        total_return = (self.portfolio_value.iloc[-1] / self.portfolio_value.iloc[0]) - 1
        metrics['Total Return'] = total_return

        # 年化收益率
        annual_return = (1 + total_return) ** (252 / len(self.portfolio_value)) - 1
        metrics['Annual Return'] = annual_return

        # 年化波动率
        annual_volatility = portfolio_returns.std() * np.sqrt(252)
        metrics['Annual Volatility'] = annual_volatility

        # 夏普比率
        risk_free_rate = 0.02  # 假设无风险利率为2%
        sharpe_ratio = (annual_return - risk_free_rate) / annual_volatility
        metrics['Sharpe Ratio'] = sharpe_ratio

        # 最大回撤
        cumulative_returns = (1 + portfolio_returns).cumprod()
        running_max = cumulative_returns.expanding().max()
        drawdown = (cumulative_returns - running_max) / running_max
        max_drawdown = drawdown.min()
        metrics['Max Drawdown'] = max_drawdown

        # 胜率
        win_rate = (portfolio_returns > 0).mean()
        metrics['Win Rate'] = win_rate

        # 如果有基准数据，计算相对指标
        if benchmark_data is not None:
            benchmark_returns = benchmark_data.pct_change().dropna()
            beta = portfolio_returns.cov(benchmark_returns) / benchmark_returns.var()
            alpha = annual_return - risk_free_rate - beta * (benchmark_returns.mean() * 252 - risk_free_rate)
            metrics['Beta'] = beta
            metrics['Alpha'] = alpha

        return metrics

    def plot_performance(self, benchmark_data=None):
        """绘制回测结果"""
        if self.portfolio_value is None:
            raise ValueError("请先进行回测")

        fig, axes = plt.subplots(2, 2, figsize=(15, 10))

        # 投资组合价值
        axes[0, 0].plot(self.portfolio_value.index, self.portfolio_value, label='策略价值', linewidth=2)
        if benchmark_data is not None:
            benchmark_norm = benchmark_data * (self.portfolio_value.iloc[0] / benchmark_data.iloc[0])
            axes[0, 0].plot(benchmark_norm.index, benchmark_norm, label='基准', alpha=0.7)
        axes[0, 0].set_title('投资组合价值')
        axes[0, 0].legend()
        axes[0, 0].grid(True, alpha=0.3)

        # 收益率分布
        portfolio_returns = self.portfolio_value.pct_change().dropna()
        axes[0, 1].hist(portfolio_returns, bins=50, alpha=0.7, density=True)
        axes[0, 1].axvline(portfolio_returns.mean(), color='red', linestyle='--', label='平均收益率')
        axes[0, 1].set_title('收益率分布')
        axes[0, 1].legend()
        axes[0, 1].grid(True, alpha=0.3)

        # 回撤
        cumulative_returns = (1 + portfolio_returns).cumprod()
        running_max = cumulative_returns.expanding().max()
        drawdown = (cumulative_returns - running_max) / running_max
        axes[1, 0].fill_between(drawdown.index, drawdown, 0, alpha=0.3, color='red')
        axes[1, 0].plot(drawdown.index, drawdown, color='red')
        axes[1, 0].set_title('回撤')
        axes[1, 0].grid(True, alpha=0.3)

        # 滚动夏普比率
        rolling_sharpe = (portfolio_returns.rolling(window=252).mean() * 252 - 0.02) / \
                        (portfolio_returns.rolling(window=252).std() * np.sqrt(252))
        axes[1, 1].plot(rolling_sharpe.index, rolling_sharpe, label='滚动夏普比率')
        axes[1, 1].axhline(y=0, color='red', linestyle='--', alpha=0.7)
        axes[1, 1].set_title('滚动夏普比率')
        axes[1, 1].legend()
        axes[1, 1].grid(True, alpha=0.3)

        plt.tight_layout()
        plt.show()

# 使用示例
tech_stocks = ['AAPL', 'MSFT', 'GOOGL', 'AMZN', 'META', 'TSLA', 'NVDA', 'INTC']
strategy = MomentumStrategy(tech_stocks, lookback_period=6, rebalance_period=1)

# 获取基准数据
benchmark = yf.download('SPY', start='2020-01-01', end='2024-01-01')['Adj Close']

# 执行回测
strategy.fetch_data('2020-01-01', '2024-01-01')
portfolio, portfolio_value = strategy.backtest(initial_capital=100000, top_n=5)

# 计算性能指标
metrics = strategy.calculate_performance_metrics(benchmark)
print("策略性能指标:")
for key, value in metrics.items():
    print(f"{key}: {value:.4f}")

# 绘制结果
strategy.plot_performance(benchmark)
```

## 案例三：风险管理工具

### 3.1 VaR计算系统

```python
class RiskManager:
    """
    风险管理工具
    """

    def __init__(self, tickers):
        self.tickers = tickers
        self.data = None
        self.returns = None

    def fetch_data(self, start_date, end_date):
        """获取股票数据"""
        self.data = yf.download(self.tickers, start=start_date, end=end_date)['Adj Close']
        self.returns = self.data.pct_change().dropna()
        return self.data

    def calculate_var(self, confidence_level=0.95, holding_period=1):
        """计算VaR"""
        if self.returns is None:
            raise ValueError("请先获取数据")

        var_results = {}

        for ticker in self.tickers:
            returns = self.returns[ticker]

            # 历史模拟法
            var_historical = returns.quantile(1 - confidence_level) * np.sqrt(holding_period)

            # 参数法（假设正态分布）
            var_parametric = (returns.mean() + returns.std() * norm.ppf(1 - confidence_level)) * np.sqrt(holding_period)

            # 蒙特卡洛模拟
            np.random.seed(42)
            simulated_returns = np.random.normal(returns.mean(), returns.std(), 10000)
            var_monte_carlo = np.percentile(simulated_returns, (1 - confidence_level) * 100) * np.sqrt(holding_period)

            var_results[ticker] = {
                'Historical VaR': var_historical,
                'Parametric VaR': var_parametric,
                'Monte Carlo VaR': var_monte_carlo
            }

        return var_results

    def calculate_expected_shortfall(self, confidence_level=0.95):
        """计算Expected Shortfall (CVaR)"""
        if self.returns is None:
            raise ValueError("请先获取数据")

        es_results = {}

        for ticker in self.tickers:
            returns = self.returns[ticker]
            var_level = returns.quantile(1 - confidence_level)
            es = returns[returns <= var_level].mean()
            es_results[ticker] = es

        return es_results

    def calculate_beta(self, market_ticker='SPY'):
        """计算Beta系数"""
        if self.returns is None:
            raise ValueError("请先获取数据")

        # 获取市场数据
        market_data = yf.download(market_ticker, start=self.returns.index[0], end=self.returns.index[-1])['Adj Close']
        market_returns = market_data.pct_change().dropna()

        # 对齐日期
        aligned_returns = pd.concat([self.returns, market_returns], axis=1, join='inner')
        aligned_returns.columns = list(self.tickers) + [market_ticker]

        beta_results = {}
        for ticker in self.tickers:
            if ticker in aligned_returns.columns:
                covariance = aligned_returns[ticker].cov(aligned_returns[market_ticker])
                market_variance = aligned_returns[market_ticker].var()
                beta = covariance / market_variance
                beta_results[ticker] = beta

        return beta_results

    def stress_testing(self, scenarios):
        """压力测试"""
        if self.returns is None:
            raise ValueError("请先获取数据")

        stress_results = {}

        for scenario_name, scenario_params in scenarios.items():
            scenario_returns = {}

            for ticker in self.tickers:
                returns = self.returns[ticker]

                if scenario_params['type'] == 'shock':
                    # 价格冲击
                    shock_factor = scenario_params['factor']
                    shocked_returns = returns + shock_factor
                    scenario_returns[ticker] = shocked_returns

                elif scenario_params['type'] == 'volatility':
                    # 波动率冲击
                    vol_factor = scenario_params['factor']
                    new_vol = returns.std() * vol_factor
                    shocked_returns = np.random.normal(returns.mean(), new_vol, len(returns))
                    scenario_returns[ticker] = shocked_returns

            stress_results[scenario_name] = scenario_returns

        return stress_results

    def plot_risk_metrics(self):
        """绘制风险指标"""
        if self.returns is None:
            raise ValueError("请先获取数据")

        fig, axes = plt.subplots(2, 2, figsize=(15, 10))

        # 收益率分布
        for ticker in self.tickers[:3]:  # 只显示前3个股票
            axes[0, 0].hist(self.returns[ticker], bins=50, alpha=0.7, label=ticker, density=True)
        axes[0, 0].set_title('收益率分布')
        axes[0, 0].legend()
        axes[0, 0].grid(True, alpha=0.3)

        # 滚动波动率
        rolling_vol = self.returns.rolling(window=30).std() * np.sqrt(252)
        for ticker in self.tickers[:3]:
            axes[0, 1].plot(rolling_vol.index, rolling_vol[ticker], label=ticker)
        axes[0, 1].set_title('滚动波动率 (30天)')
        axes[0, 1].legend()
        axes[0, 1].grid(True, alpha=0.3)

        # 相关性矩阵
        correlation_matrix = self.returns.corr()
        sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', center=0,
                   square=True, ax=axes[1, 0])
        axes[1, 0].set_title('相关性矩阵')

        # 最大回撤
        cumulative_returns = (1 + self.returns).cumprod()
        running_max = cumulative_returns.expanding().max()
        drawdown = (cumulative_returns - running_max) / running_max

        for ticker in self.tickers[:3]:
            axes[1, 1].plot(drawdown.index, drawdown[ticker], label=ticker)
        axes[1, 1].set_title('最大回撤')
        axes[1, 1].legend()
        axes[1, 1].grid(True, alpha=0.3)

        plt.tight_layout()
        plt.show()

# 使用示例
portfolio_stocks = ['AAPL', 'MSFT', 'GOOGL', 'AMZN', 'JPM', 'BAC', 'XOM', 'CVX']
risk_manager = RiskManager(portfolio_stocks)

# 获取数据
risk_manager.fetch_data('2020-01-01', '2024-01-01')

# 计算VaR
var_results = risk_manager.calculate_var(confidence_level=0.95)
print("VaR计算结果:")
for ticker, var_dict in var_results.items():
    print(f"{ticker}:")
    for method, value in var_dict.items():
        print(f"  {method}: {value:.4f}")

# 计算Beta
beta_results = risk_manager.calculate_beta()
print("\nBeta系数:")
for ticker, beta in beta_results.items():
    print(f"{ticker}: {beta:.4f}")

# 压力测试
stress_scenarios = {
    'Market Crash': {'type': 'shock', 'factor': -0.10},
    'Volatility Spike': {'type': 'volatility', 'factor': 2.0}
}
stress_results = risk_manager.stress_testing(stress_scenarios)

# 绘制风险指标
risk_manager.plot_risk_metrics()
```

## 案例四：基本面分析系统

### 4.1 财务健康度评估

```python
class FundamentalAnalyzer:
    """
    基本面分析工具
    """

    def __init__(self, ticker):
        self.ticker = yf.Ticker(ticker)
        self.info = None
        self.financials = None
        self.balance_sheet = None
        self.cashflow = None

    def fetch_fundamental_data(self):
        """获取基本面数据"""
        self.info = self.ticker.info
        self.financials = self.ticker.financials
        self.balance_sheet = self.ticker.balance_sheet
        self.cashflow = self.ticker.cashflow

        return {
            'info': self.info,
            'financials': self.financials,
            'balance_sheet': self.balance_sheet,
            'cashflow': self.cashflow
        }

    def calculate_profitability_ratios(self):
        """计算盈利能力比率"""
        if self.financials is None:
            raise ValueError("请先获取财务数据")

        # 获取关键数据
        revenue = self.financials.loc['Total Revenue']
        net_income = self.financials.loc['Net Income']
        total_assets = self.balance_sheet.loc['Total Assets']
        total_equity = self.balance_sheet.loc['Total Stockholder Equity']

        ratios = {}

        # 毛利率
        if 'Gross Profit' in self.financials.index:
            gross_profit = self.financials.loc['Gross Profit']
            ratios['Gross Margin'] = (gross_profit / revenue).dropna()

        # 净利率
        ratios['Net Margin'] = (net_income / revenue).dropna()

        # 资产收益率 (ROA)
        ratios['ROA'] = (net_income / total_assets).dropna()

        # 净资产收益率 (ROE)
        ratios['ROE'] = (net_income / total_equity).dropna()

        return ratios

    def calculate_liquidity_ratios(self):
        """计算流动性比率"""
        if self.balance_sheet is None:
            raise ValueError("请先获取财务数据")

        current_assets = self.balance_sheet.loc['Total Current Assets']
        current_liabilities = self.balance_sheet.loc['Total Current Liabilities']

        ratios = {}

        # 流动比率
        ratios['Current Ratio'] = (current_assets / current_liabilities).dropna()

        # 速动比率
        if 'Inventory' in self.balance_sheet.index:
            inventory = self.balance_sheet.loc['Inventory']
            quick_assets = current_assets - inventory
            ratios['Quick Ratio'] = (quick_assets / current_liabilities).dropna()

        return ratios

    def calculate_solvency_ratios(self):
        """计算偿债能力比率"""
        if self.balance_sheet is None or self.financials is None:
            raise ValueError("请先获取财务数据")

        total_debt = self.balance_sheet.loc['Total Debt']
        total_assets = self.balance_sheet.loc['Total Assets']
        total_equity = self.balance_sheet.loc['Total Stockholder Equity']
        ebit = self.financials.loc['EBIT']

        ratios = {}

        # 资产负债率
        ratios['Debt to Assets'] = (total_debt / total_assets).dropna()

        # 产权比率
        ratios['Debt to Equity'] = (total_debt / total_equity).dropna()

        # 利息保障倍数
        if 'Interest Expense' in self.financials.index:
            interest_expense = self.financials.loc['Interest Expense']
            ratios['Interest Coverage'] = (ebit / interest_expense.abs()).dropna()

        return ratios

    def calculate_efficiency_ratios(self):
        """计算效率比率"""
        if self.financials is None or self.balance_sheet is None:
            raise ValueError("请先获取财务数据")

        revenue = self.financials.loc['Total Revenue']
        total_assets = self.balance_sheet.loc['Total Assets']
        inventory = self.balance_sheet.loc.get('Inventory', pd.Series(0, index=revenue.index))

        ratios = {}

        # 资产周转率
        ratios['Asset Turnover'] = (revenue / total_assets).dropna()

        # 库存周转率
        if 'Cost Of Revenue' in self.financials.index:
            cost_of_revenue = self.financials.loc['Cost Of Revenue']
            ratios['Inventory Turnover'] = (cost_of_revenue / inventory).dropna()

        return ratios

    def calculate_valuation_metrics(self):
        """计算估值指标"""
        if self.info is None:
            raise ValueError("请先获取公司信息")

        metrics = {}

        # 市盈率
        metrics['P/E Ratio'] = self.info.get('trailingPE', None)

        # 市净率
        metrics['P/B Ratio'] = self.info.get('priceToBook', None)

        # 市销率
        metrics['P/S Ratio'] = self.info.get('priceToSalesTrailing12Months', None)

        # EV/EBITDA
        metrics['EV/EBITDA'] = self.info.get('enterpriseToEbitda', None)

        # 股息率
        metrics['Dividend Yield'] = self.info.get('dividendYield', None)

        # PEG比率
        metrics['PEG Ratio'] = self.info.get('pegRatio', None)

        return metrics

    def generate_financial_health_score(self):
        """生成财务健康度评分"""
        profitability = self.calculate_profitability_ratios()
        liquidity = self.calculate_liquidity_ratios()
        solvency = self.calculate_solvency_ratios()
        efficiency = self.calculate_efficiency_ratios()

        # 定义权重
        weights = {
            'profitability': 0.3,
            'liquidity': 0.25,
            'solvency': 0.25,
            'efficiency': 0.2
        }

        # 计算各项得分
        scores = {}

        # 盈利能力得分
        if 'ROE' in profitability:
            roe_scores = profitability['ROE'].apply(lambda x: min(x * 10, 100))  # ROE > 10% 得满分
            scores['profitability'] = roe_scores.mean()

        # 流动性得分
        if 'Current Ratio' in liquidity:
            current_scores = liquidity['Current Ratio'].apply(lambda x: min(x * 25, 100))  # 流动比率 > 4 得满分
            scores['liquidity'] = current_scores.mean()

        # 偿债能力得分
        if 'Debt to Equity' in solvency:
            debt_scores = solvency['Debt to Equity'].apply(lambda x: max(100 - x * 25, 0))  # 负债率 < 4 得满分
            scores['solvency'] = debt_scores.mean()

        # 效率得分
        if 'Asset Turnover' in efficiency:
            turnover_scores = efficiency['Asset Turnover'].apply(lambda x: min(x * 25, 100))  # 周转率 > 4 得满分
            scores['efficiency'] = turnover_scores.mean()

        # 计算总分
        total_score = sum(scores[key] * weights[key] for key in scores)

        return {
            'total_score': total_score,
            'category_scores': scores,
            'weights': weights
        }

    def plot_financial_analysis(self):
        """绘制财务分析图表"""
        if self.financials is None:
            raise ValueError("请先获取财务数据")

        fig, axes = plt.subplots(2, 3, figsize=(18, 12))

        # 收入趋势
        revenue = self.financials.loc['Total Revenue']
        axes[0, 0].plot(revenue.index, revenue.values, marker='o', linewidth=2)
        axes[0, 0].set_title('收入趋势')
        axes[0, 0].tick_params(axis='x', rotation=45)
        axes[0, 0].grid(True, alpha=0.3)

        # 净利润趋势
        net_income = self.financials.loc['Net Income']
        axes[0, 1].plot(net_income.index, net_income.values, marker='o', color='green', linewidth=2)
        axes[0, 1].set_title('净利润趋势')
        axes[0, 1].tick_params(axis='x', rotation=45)
        axes[0, 1].grid(True, alpha=0.3)

        # 盈利能力比率
        profitability = self.calculate_profitability_ratios()
        for ratio_name, ratio_data in profitability.items():
            if not ratio_data.empty:
                axes[0, 2].plot(ratio_data.index, ratio_data.values, marker='o', label=ratio_name)
        axes[0, 2].set_title('盈利能力比率')
        axes[0, 2].legend()
        axes[0, 2].tick_params(axis='x', rotation=45)
        axes[0, 2].grid(True, alpha=0.3)

        # 流动性比率
        liquidity = self.calculate_liquidity_ratios()
        for ratio_name, ratio_data in liquidity.items():
            if not ratio_data.empty:
                axes[1, 0].plot(ratio_data.index, ratio_data.values, marker='o', label=ratio_name)
        axes[1, 0].set_title('流动性比率')
        axes[1, 0].legend()
        axes[1, 0].tick_params(axis='x', rotation=45)
        axes[1, 0].grid(True, alpha=0.3)

        # 偿债能力比率
        solvency = self.calculate_solvency_ratios()
        for ratio_name, ratio_data in solvency.items():
            if not ratio_data.empty:
                axes[1, 1].plot(ratio_data.index, ratio_data.values, marker='o', label=ratio_name)
        axes[1, 1].set_title('偿债能力比率')
        axes[1, 1].legend()
        axes[1, 1].tick_params(axis='x', rotation=45)
        axes[1, 1].grid(True, alpha=0.3)

        # 资产负债表结构
        total_assets = self.balance_sheet.loc['Total Assets']
        total_liabilities = self.balance_sheet.loc['Total Liabilities Net Minority Interest']
        total_equity = self.balance_sheet.loc['Total Stockholder Equity']

        x = range(len(total_assets.index))
        width = 0.25

        axes[1, 2].bar([i - width for i in x], total_assets.values / 1e9, width, label='总资产', alpha=0.7)
        axes[1, 2].bar([i for i in x], total_liabilities.values / 1e9, width, label='总负债', alpha=0.7)
        axes[1, 2].bar([i + width for i in x], total_equity.values / 1e9, width, label='股东权益', alpha=0.7)

        axes[1, 2].set_title('资产负债表结构 (十亿美元)')
        axes[1, 2].set_xticks(x)
        axes[1, 2].set_xticklabels([str(date.year) for date in total_assets.index])
        axes[1, 2].legend()
        axes[1, 2].grid(True, alpha=0.3)

        plt.tight_layout()
        plt.show()

# 使用示例
analyzer = FundamentalAnalyzer('AAPL')
analyzer.fetch_fundamental_data()

# 计算各项比率
profitability = analyzer.calculate_profitability_ratios()
liquidity = analyzer.calculate_liquidity_ratios()
solvency = analyzer.calculate_solvency_ratios()
efficiency = analyzer.calculate_efficiency_ratios()
valuation = analyzer.calculate_valuation_metrics()

# 生成财务健康度评分
health_score = analyzer.generate_financial_health_score()
print(f"财务健康度评分: {health_score['total_score']:.2f}")

# 显示估值指标
print("\n估值指标:")
for metric, value in valuation.items():
    if value is not None:
        print(f"{metric}: {value:.4f}")

# 绘制财务分析图表
analyzer.plot_financial_analysis()
```

## 案例五：实时监控系统

### 5.1 价格监控与提醒系统

```python
import time
import threading
from datetime import datetime
import smtplib
from email.mime.text import MIMEText
import requests

class PriceMonitor:
    """
    实时价格监控系统
    """

    def __init__(self, tickers, check_interval=60):
        self.tickers = tickers
        self.check_interval = check_interval  # 检查间隔（秒）
        self.price_history = {}
        self.alerts = []
        self.is_running = False
        self.monitor_thread = None

        # 邮件配置
        self.email_config = {
            'smtp_server': 'smtp.gmail.com',
            'smtp_port': 587,
            'email': None,
            'password': None
        }

    def set_email_config(self, email, password):
        """设置邮件配置"""
        self.email_config['email'] = email
        self.email_config['password'] = password

    def get_current_price(self, ticker):
        """获取当前价格"""
        try:
            ticker_obj = yf.Ticker(ticker)
            info = ticker_obj.info
            return info.get('regularMarketPrice', None)
        except Exception as e:
            print(f"获取 {ticker} 价格失败: {e}")
            return None

    def check_price_change(self, ticker, threshold_percent=5.0):
        """检查价格变化"""
        current_price = self.get_current_price(ticker)
        if current_price is None:
            return None

        if ticker not in self.price_history:
            self.price_history[ticker] = current_price
            return None

        previous_price = self.price_history[ticker]
        price_change = ((current_price - previous_price) / previous_price) * 100

        # 更新价格历史
        self.price_history[ticker] = current_price

        return {
            'ticker': ticker,
            'previous_price': previous_price,
            'current_price': current_price,
            'change_percent': price_change,
            'timestamp': datetime.now()
        }

    def add_alert(self, ticker, condition_type, threshold, message_template):
        """添加价格提醒"""
        alert = {
            'ticker': ticker,
            'condition_type': condition_type,  # 'price_above', 'price_below', 'change_above', 'change_below'
            'threshold': threshold,
            'message_template': message_template,
            'triggered': False,
            'created_at': datetime.now()
        }
        self.alerts.append(alert)

    def check_alerts(self):
        """检查所有提醒条件"""
        triggered_alerts = []

        for alert in self.alerts:
            if alert['triggered']:
                continue

            current_price = self.get_current_price(alert['ticker'])
            if current_price is None:
                continue

            triggered = False
            message = ""

            if alert['condition_type'] == 'price_above' and current_price > alert['threshold']:
                triggered = True
                message = alert['message_template'].format(
                    ticker=alert['ticker'],
                    price=current_price,
                    threshold=alert['threshold']
                )
            elif alert['condition_type'] == 'price_below' and current_price < alert['threshold']:
                triggered = True
                message = alert['message_template'].format(
                    ticker=alert['ticker'],
                    price=current_price,
                    threshold=alert['threshold']
                )

            if triggered:
                alert['triggered'] = True
                alert['triggered_at'] = datetime.now()
                triggered_alerts.append({
                    'alert': alert,
                    'message': message
                })

        return triggered_alerts

    def send_email_alert(self, subject, message):
        """发送邮件提醒"""
        if not self.email_config['email'] or not self.email_config['password']:
            print("邮件配置未设置，无法发送邮件")
            return False

        try:
            msg = MIMEText(message)
            msg['Subject'] = subject
            msg['From'] = self.email_config['email']
            msg['To'] = self.email_config['email']

            server = smtplib.SMTP(self.email_config['smtp_server'], self.email_config['smtp_port'])
            server.starttls()
            server.login(self.email_config['email'], self.email_config['password'])
            server.send_message(msg)
            server.quit()

            print(f"邮件提醒已发送: {subject}")
            return True

        except Exception as e:
            print(f"发送邮件失败: {e}")
            return False

    def send_webhook_alert(self, webhook_url, message):
        """发送Webhook提醒"""
        try:
            payload = {
                'text': message,
                'timestamp': datetime.now().isoformat()
            }
            response = requests.post(webhook_url, json=payload)
            if response.status_code == 200:
                print("Webhook提醒已发送")
                return True
            else:
                print(f"Webhook发送失败: {response.status_code}")
                return False

        except Exception as e:
            print(f"发送Webhook失败: {e}")
            return False

    def monitor_loop(self):
        """监控循环"""
        print(f"开始监控 {len(self.tickers)} 个股票，检查间隔: {self.check_interval} 秒")

        while self.is_running:
            try:
                # 检查价格变化
                for ticker in self.tickers:
                    change_info = self.check_price_change(ticker, threshold_percent=2.0)
                    if change_info and abs(change_info['change_percent']) > 2.0:
                        print(f"价格变化提醒: {change_info['ticker']} {change_info['change_percent']:.2f}%")

                # 检查提醒条件
                triggered_alerts = self.check_alerts()
                for alert_info in triggered_alerts:
                    alert = alert_info['alert']
                    message = alert_info['message']

                    print(f"提醒触发: {message}")

                    # 发送邮件提醒
                    if self.email_config['email']:
                        self.send_email_alert(
                            f"股票提醒: {alert['ticker']}",
                            message
                        )

                time.sleep(self.check_interval)

            except KeyboardInterrupt:
                print("监控已停止")
                break
            except Exception as e:
                print(f"监控出错: {e}")
                time.sleep(self.check_interval)

    def start_monitoring(self):
        """开始监控"""
        if self.is_running:
            print("监控已在运行中")
            return

        self.is_running = True
        self.monitor_thread = threading.Thread(target=self.monitor_loop)
        self.monitor_thread.daemon = True
        self.monitor_thread.start()

    def stop_monitoring(self):
        """停止监控"""
        self.is_running = False
        if self.monitor_thread:
            self.monitor_thread.join()

    def get_status(self):
        """获取监控状态"""
        return {
            'is_running': self.is_running,
            'tickers': self.tickers,
            'price_history': self.price_history,
            'alerts_count': len(self.alerts),
            'triggered_alerts': len([a for a in self.alerts if a['triggered']])
        }

# 使用示例
if __name__ == "__main__":
    # 创建监控器
    monitor = PriceMonitor(['AAPL', 'MSFT', 'GOOGL', 'TSLA'], check_interval=30)

    # 添加价格提醒
    monitor.add_alert('AAPL', 'price_above', 180.0,
                    "AAPL 价格突破 {price:.2f}，超过阈值 {threshold:.2f}")

    monitor.add_alert('TSLA', 'price_below', 200.0,
                    "TSLA 价格跌破 {price:.2f}，低于阈值 {threshold:.2f}")

    # 设置邮件配置（可选）
    # monitor.set_email_config('your_email@gmail.com', 'your_password')

    # 开始监控
    monitor.start_monitoring()

    try:
        # 让程序运行一段时间
        time.sleep(300)  # 5分钟
    except KeyboardInterrupt:
        pass
    finally:
        # 停止监控
        monitor.stop_monitoring()
        print("监控已停止")
```

## 最佳实践总结

### 1. 数据获取最佳实践

```python
# 批量获取数据
data = yf.download(['AAPL', 'MSFT', 'GOOGL'], period='1y')

# 合理的时间范围
data = yf.Ticker('AAPL').history(period='2y')  # 避免使用 'max'

# 处理时区
data = yf.Ticker('AAPL').history(period='1y', timezone='UTC')
```

### 2. 性能优化最佳实践

```python
# 使用缓存
yf.set_tz_cache_location('/custom/cache/path')

# 并行处理
tickers = ['AAPL', 'MSFT', 'GOOGL', 'AMZN']
data = yf.download(tickers, threads=True)

# 内存管理
large_data = yf.download(large_ticker_list, period='10y')
processed_data = process_data(large_data)
del large_data  # 释放内存
```

### 3. 错误处理最佳实践

```python
def safe_data_fetch(ticker, max_retries=3):
    for i in range(max_retries):
        try:
            return yf.Ticker(ticker).history()
        except Exception as e:
            if i == max_retries - 1:
                raise
            time.sleep(2 ** i)  # 指数退避

# 数据验证
data = yf.Ticker('AAPL').history()
if data.empty or data.isnull().values.any():
    print("数据质量有问题，需要处理")
```

### 4. 数据分析最佳实践

```python
# 技术分析
def calculate_technical_indicators(data):
    data['MA20'] = data['Close'].rolling(window=20).mean()
    data['RSI'] = calculate_rsi(data['Close'])
    data['MACD'] = calculate_macd(data['Close'])
    return data

# 风险管理
def calculate_portfolio_risk(returns):
    volatility = returns.std() * np.sqrt(252)
    var = returns.quantile(0.05)
    return volatility, var
```

## 总结

通过这一系列的实战案例，我们展示了 yfinance 在实际金融数据分析中的强大应用能力：

### 核心优势
1. **功能全面**：从技术分析到基本面分析，从风险管理到实时监控
2. **性能优异**：支持批量操作、并行处理和智能缓存
3. **易于使用**：简洁的 API 设计，丰富的文档支持
4. **可扩展性**：灵活的架构支持自定义扩展

### 应用场景
- **量化投资**：策略回测、风险管理
- **基本面分析**：财务分析、估值模型
- **技术分析**：指标计算、图表分析
- **实时监控**：价格提醒、异常检测

### 技术要点
- 数据获取和清洗
- 指标计算和分析
- 风险管理
- 性能优化
- 错误处理

通过深入理解 yfinance 的内部机制和最佳实践，开发者可以构建更加专业和可靠的金融数据分析系统。

---

*本文是 yfinance 项目深度解析系列的最后一篇，通过实战案例展示了 yfinance 的实际应用价值。*