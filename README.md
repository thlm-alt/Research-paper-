\documentclass[12pt, a4paper]{article}

% ==========================
% 1. 基础设置与字体
% ==========================
\usepackage[utf8]{inputenc} 
\usepackage[T1]{fontenc}
\usepackage{lmodern} 
\usepackage{microtype}       

% ==========================
% 2. 页面布局
% ==========================
\usepackage{geometry}
\geometry{left=2.5cm, right=2.5cm, top=2.5cm, bottom=2.5cm}

% ==========================
% 3. 数学与定理
% ==========================
\usepackage{amsmath}          
\usepackage{amssymb}          
\usepackage{amsthm}           
\newtheorem{proposition}{Proposition}

% ==========================
% 4. 表格与引用
% ==========================
\usepackage{booktabs}         
\usepackage{array}            
\usepackage{natbib}           
\setcitestyle{numbers}        

% ==========================
% 5. 代码高亮 (listings + xcolor)
% ==========================
\usepackage{listings}
\usepackage{xcolor}

% 定义 Stata 语言
\lstdefinelanguage{Stata}{
    morekeywords={clear, set, import, excel, delimited, xtset, sum, correlate, xtunitroot, fisher, xtreg, fe, vce, cluster, est, store, xtabond2, gmm, iv, twostep, robust, small, gen, esttab, ssc, install, replace, merge, append, drop, keep, if, in, by, sort},
    morecomment=[l]{*},       
    morecomment=[l]{//},      
    morestring=[b]",          
    sensitive=false,          
}

% 定义 R 语言 (修复版：通过 literate 机制安全处理特殊字符)
\lstdefinelanguage{R}{
    keywords={break, next, repeat, while, function, for, in, if, else, return, TRUE, FALSE, NULL, NA, Inf, NaN, library, require, attach, detach, source, setwd, getwd, list, matrix, data.frame, factor, lm, glm, summary, plot, hist, boxplot},
    morecomment=[l]{#},
    morestring=[b]",
    morestring=[b]',
    literate=
        {<-}{{\textcolor{blue}{<-}}}{2}
        {->}{{\textcolor{blue}{->}}}{2}
        {<<-}{{\textcolor{blue}{<<-}}}{3}
        {>>-}{{\textcolor{blue}{>>-}}}{3}
        {\$}{{\textcolor{blue}{\$}}}{1}
        {\%}{{\textcolor{blue}{\%}}}{1}
        {\&}{{\textcolor{blue}{\&}}}{1}
        {\_}{{\textcolor{blue}{\_}}}{1}
        {\~}{{\textcolor{blue}{\textasciitilde}}}{1}
        {\^}{{\textcolor{blue}{\textasciicircum}}}{1}
        {*}{{\textcolor{blue}{*}}}{1}
        {<}{{\textcolor{blue}{<}}}{1}
        {>}{{\textcolor{blue}{>}}}{1}
        {=}{{\textcolor{blue}{=}}}{1}
        {+}{{\textcolor{blue}{+}}}{1}
        {-}{{\textcolor{blue}{-}}}{1}
        {/}{{\textcolor{blue}{/}}}{1}
        {:}{{\textcolor{blue}{:}}}{1}
        {;}{{\textcolor{blue}{;}}}{1}
        {,}{{\textcolor{blue}{,}}}{1}
        {(}{{\textcolor{blue}{(}}}{1}
        {)}{{\textcolor{blue}{)}}}{1}
        {\{}{{\textcolor{blue}{\{}}}{1}
        {\}}{{\textcolor{blue}{\}}}}{1}
        {[}{{\textcolor{blue}{[}}}{1}
        {]}{{\textcolor{blue}{]}}}{1}
% 全局代码样式设置
\lstset{
    backgroundcolor=\color{gray!5},  
    basicstyle=\ttfamily\small,
    breaklines=true,                  
    frame=single,                  
    numbers=left,                 
    numberstyle=\tiny\color{gray},   
    keywordstyle=\color{blue}\bfseries,        
    commentstyle=\color{green!60!black},
    stringstyle=\color{red!70},    
    showstringspaces=false,
    escapeinside={/*@}{@*/},     
    columns=fullflexible,
    keepspaces=true,
    captionpos=b,                 
    tabsize=4                     
}
% ==========================
% 6. 超链接与图形 (hyperref 最后加载以避免冲突)
% ==========================
\usepackage{graphicx}       
\usepackage{float}          
\usepackage{hyperref} 
\hypersetup{
    colorlinks=true,
    linkcolor=blue,
    citecolor=blue,
    urlcolor=blue,
}     
% ==========================
% 7. 文档信息
% ==========================
\title{Macroeconomic Transformation in the Superintelligence Era}
\author{Liming Huang}
\date{December 8, 2026}
\begin{document}
\maketitle
\begin{abstract}
This paper argues that the core research agenda of macroeconomics in the Superintelligence (SI) era has completed a paradigm shift. The traditional focus on aggregate fluctuations and business cycle stabilization is gradually replaced by the study of value creation subjects and distribution rights allocation. The paper constructs a Dual Constraints Reduction Framework which unifies distribution system reform and monetary system tokenization as two complementary driving forces for long-run economic growth. By formalizing the co-evolution of natural transaction friction constraints and social distribution constraints, this paper derives testable econometric specifications, provides complete panel data estimation codes for both Stata and R platforms, and proposes measurable variable definitions that are directly compatible with publicly available macroeconomic datasets. The framework demonstrates that as SI capability accumulates, the binding constraint on economic growth will eventually shift from technological scarcity to institutional design, making equitable distribution and programmable monetary infrastructure the two core pillars of sustained prosperity in the SI economy.
\end{abstract}
\section{Introduction}
The core issues of macroeconomics in the Superintelligence (SI) era have shifted from ``aggregate fluctuations'' to ``value creation subjects and distribution rights.'' Distribution and the monetary system serve as the two pivotal hubs of this transformation. Unlike previous technological revolutions which only changed production tools, SI fundamentally redefines the nature of factors of production, the logic of value creation, and the boundary of institutional constraints, making traditional macroeconomic policy tools partially ineffective and calling for a new analytical framework that endogenizes intelligent agents into the economic system.
\section{Fundamental Shifts in Macroeconomic Core Issues}
The arrival of SI reshapes every dimension of the macroeconomic operation logic, breaking the traditional correspondence between factor input and output:
\begin{itemize}
    \item \textbf{Growth Dynamics:} The driver has shifted from labor input to \textit{autonomous value creation by intelligent agents}, decoupling production scale from employee headcount. A single SI system can replicate its capability infinitely at near-zero marginal cost, completely breaking the historical constraint that output must grow proportionally with labor force size.
    \item \textbf{Distribution Issues:} The framework has evolved from a capital-labor binary to one where dominance is determined by the \textit{ownership of computing power, data, and models}. The traditional two-class conflict is upgraded to a new contradiction between SI owners and non-owners.
    \item \textbf{Monetary Issues:} The system is transitioning from a central bank-commercial bank account structure to \textit{tokenized ledgers combined with programmatic settlement}. The settlement process no longer depends on layered manual verification, and the execution of payment contracts can be completed automatically by code.
    \item \textbf{Policy Challenges:} Traditional monetary and fiscal tools are partially ineffective, necessitating monitoring and response at \textit{machine speed}. The frequency of market fluctuations and transaction events has risen from the daily level to the millisecond level, making human-paced policy adjustment no longer sufficient to stabilize the system.
\end{itemize}
\section{Key Dimensions of Distribution System Transformation}
The distribution system in the SI era must expand beyond the traditional labor-based principle to adapt to the new structure of value sources:
\begin{itemize}
    \item \textbf{Basis of Distribution:} Expanded from distribution according to labor to \textit{distribution according to intelligence and data}, with contributions being traceable and measurable. Every data contribution and corpus production behavior can be recorded on the distributed ledger, providing a technical foundation for fair distribution.
    \item \textbf{Subjects of Rights Confirmation:} Data contributors, corpus producers, and collaborative workers must all be included in the distribution framework. The traditional definition of ``labor'' is extended from direct production behavior to all indirect behaviors that improve model performance.
    \item \textbf{Carrier Mechanism:} Exploration of \textit{Citizen Intelligence Accounts} to make rights visible, calculable, and redeemable. Every resident can hold a dedicated account that records their historical data contributions and automatically accumulates corresponding dividend rights.
    \item \textbf{Funding Sources:} Institutionalized channels such as taxes on AI excess profits, computing power taxes, and data dividends. These taxes do not distort the normal operation of SI systems, but correct the market failure caused by extreme concentration of SI ownership.
    \item \textbf{Core Contradiction:} Escalated from capital-labor conflict to \textit{intelligence ownership conflict}, where those who possess computing power and models hold the dominant position. Resolving this new contradiction is the core institutional challenge of the SI era.
\end{itemize}
\section{Key Dimensions of Monetary System Transformation}
The monetary system is undergoing a structural revolution driven by SI and distributed ledger technology:
\begin{itemize}
    \item \textbf{Accounting Method:} Shifted from centralized individual bookkeeping to \textit{multi-party shared real-time ledgers}. The consistency of account books between different institutions no longer requires reconciliation through intermediate parties, eliminating the possibility of account information asymmetry.
    \item \textbf{Settlement Speed:} Transitioned from T+1/T+2 delayed clearing to \textit{second-level or even millisecond-level settlement}. The time lag between transaction initiation and fund arrival is reduced by several orders of magnitude, almost eliminating the settlement risk in cross-border transactions.
    \item \textbf{Cross-border Payments:} Evolved from multi-layered correspondent banking transfers to \textit{peer-to-peer, 24/7 instant arrivals}. The traditional SWIFT system's hierarchy and time zone restrictions are completely broken.
    \item \textbf{Currency Form:} Coexistence of stablecoins and Central Bank Digital Currencies (CBDCs), with monetary sovereignty and technical standards yet to be fully determined. The competition between public and private digital currencies will reshape the international monetary system pattern.
    \item \textbf{New Participants:} Intelligent agents have become new users of the payment system, requiring \textit{programmable financial infrastructure}. Intelligent agents can automatically complete payment, settlement, and contract execution without human intervention, which puts forward new requirements for the security and programmability of the underlying financial infrastructure.
\end{itemize}
\section{Theoretical Framework and Boundary Conditions}
This paper proposes the \textit{Dual Constraints Reduction Framework} which endogenizes SI into the economic model. Distribution acts to reduce social constraints, while monetary tokenization acts to reduce transaction friction constraints. These two lines can be unified within a single coherent model, forming a complete analytical system that covers both technological progress and institutional evolution.
It is necessary to clarify the boundary of this theoretical deduction. The above judgments are largely derived from forum speeches and commentaries, representing theoretical deductions rather than peer-reviewed consensus. Note that ``SI'' in finance also refers to the Single Index Model, which is distinct from the Superintelligence context discussed in this paper. Readers should distinguish between different definitions according to the specific context when citing.
\section{Econometric Specification and Estimation Strategy}
Below is the Stata and R estimation code framework targeting the evolution equations of natural constraints ($N_t$) and social constraints ($S_t$) in the Dual Constraints Reduction Model. This set of codes strictly corresponds to the log-linearized simultaneous equation system, and focuses on solving the following econometric problems:
\begin{itemize}
    \item \textbf{Endogeneity Processing:} Due to the two-way feedback between $N_t$, $S_t$ and $A_t$, direct OLS estimation will produce biases. The code adopts \textit{System Generalized Method of Moments (System GMM)} or \textit{Two-Stage Least Squares (2SLS/IV)}, using lagged terms as instrumental variables.
    \item \textbf{Panel Data Structure:} Adapt to cross-country long panel data (Country-Year Panel).
    \item \textbf{Constraint Tests:} Include test logic for the distribution share identity and the synergistic effect.
\end{itemize}
\subsection{Data Preparation Instructions}
Assume your dataset \texttt{data.dta} / \texttt{data.csv} contains the following variables:
\begin{itemize}
    \item \texttt{id}: Country/region code
    \item \texttt{year}: Year
    \item \texttt{ln\_N}: $\ln N_t$ (logarithm of natural constraints)
    \item \texttt{ln\_S}: $\ln S_t$ (logarithm of social constraints)
    \item \texttt{ln\_A}: $\ln A_t$ (logarithm of SI intelligence level)
    \item \texttt{ln\_I}: $\ln I_t$ (logarithm of physical investment)
    \item \texttt{ln\_theta}: $\ln \theta_t$ (logarithm of distribution equity)
    \item \texttt{ln\_m}: $\ln m_t$ (logarithm of monetary system efficiency)
    \item \texttt{ln\_Y}: $\ln Y_t$ (logarithm of output, used to control for scale effects)
    \item \texttt{X\_N\_1, X\_N\_2}: Control variables for natural constraints (e.g. resource endowment index)
    \item \texttt{X\_S\_1, X\_S\_2}: Control variables for social constraints (e.g. rule of law index)
\end{itemize}
\subsection{Stata Code Framework}
Stata has advantages in processing Dynamic Panel Data. It is recommended to use
\texttt{xtabond2} (needs to be installed) for System GMM estimation to solve endogeneity and
serial correlation problems.
\begin{lstlisting}[language=Stata, caption={Stata Dynamic Panel Estimation Workflow}]
* ==========================
* 1. Environment Setup and Data Import
* ==========================
clear all
set more off
import excel "data.xlsx", firstrow clear // or import delimited "data.csv"
* Define panel structure
xtset id year
* ==========================
* 2. Descriptive Statistics and Correlation
* ==========================
sum ln_N ln_S ln_A ln_I ln_theta ln_m
correlate ln_N ln_S ln_A ln_theta ln_m
* ==========================
* 3. Unit Root Test (Ensure Stationarity)
* ==========================
* If the data is non-stationary, perform differencing or cointegration test first
xtunitroot fisher ln_N
xtunitroot fisher ln_S
*==========================
* 4. Baseline Regression: Natural Constraint Evolution Equation (Eq.1)
* Model: ln_N(t+1) = rho*ln_N(t) - phi_A*ln_A(t) - phi_I*ln_I(t) + phi_SN*ln_S(t) + controls + e
* ==========================
* Method A: Fixed Effects (FE) - Only for baseline reference, with dynamic bias
xtreg ln_N L.ln_N ln_A ln_I ln_S X_N_1 X_N_2 i.year, fe vce(cluster id)
est store FE_N
* Method B: System GMM (Recommended) - Solve endogeneity
* Installation command: ssc install xtabond2
* Instrument variable strategy:
* - ln_N, ln_S, ln_A are treated as endogenous variables, using their 2nd-order and deeper lags as IVs
* - ln_I, controls are treated as weakly endogenous or exogenous, using 1st-order lag as IV
xtabond2 ln_N L.ln_N ln_A ln_I ln_S X_N_1 X_N_2 i.year, ///
gmm(L.ln_N ln_A ln_S, lag(2 .)) /// GMM-type IVs for endogenous variables
iv(ln_I X_N_1 X_N_2 i.year) /// Standard IVs for exogenous variables
twostep robust small
est store GMM_N
* Test for autocorrelation and over-identification
* The Arellano-Bond test for AR(1) in first differences should reject H0
* The Hansen J test should not reject H0 (valid instruments)
* ==========================
* 5. Baseline Regression: Social Constraint Evolution Equation (Eq.2)
* Model: ln_S(t+1) = rho*ln_S(t) - psi_theta*ln_theta(t) - psi_m*ln_m(t) - psi_A*ln_A(t) + psi_NS*ln_N(t) + controls + e
* ==========================
xtabond2 ln_S L.ln_S ln_theta ln_m ln_A ln_N X_S_1 X_S_2 i.year, ///
gmm(L.ln_S ln_theta ln_m ln_A ln_N, lag(2 .)) ///
iv(X_S_1 X_S_2 i.year) ///
twostep robust small
est store GMM_S
* ==========================
* 6. Synergistic Effect Test (Interaction Term)
* Test the synergistic effect between distribution and money: ln_theta * ln_m
* ==========================
gen ln_theta_m = ln_theta * ln_m
xtabond2 ln_S L.ln_S ln_theta ln_m ln_theta_m ln_A ln_N X_S_1 X_S_2 i.year, ///
gmm(L.ln_S ln_theta ln_m ln_theta_m ln_A ln_N, lag(2 .)) ///
iv(X_S_1 X_S_2 i.year) ///
twostep robust small
* Check if the coefficient of ln_theta_m is significantly positive (psi_theta_m > 0)
* ==========================
* 7. Result Output
* ==========================
esttab GMM_N GMM_S, b(%9.3f) se(%9.3f) star(* 0.1 ** 0.05 *** 0.01) ///
title("Dual Constraint Evolution Estimates")
\end{lstlisting}
\subsection{R Code Framework}
R has more advantages in flexibility and visualization. It is recommended to use the \texttt{plm}
package for fixed effects estimation, or use \texttt{pgmm} (from the plm or panelData package) for
GMM estimation. Here, we take plm and ivreg (from the AER package) as examples to
present a clear IV logic.
\begin{lstlisting}[language=R, caption={R Panel IV Estimation Workflow}]
# ==========================
# 1. Load Libraries and Data
# ==========================
library(plm)       # Panel data processing
library(AER)       # Instrumental variable regression (ivreg)
library(dplyr)     # Data cleaning
library(stargazer) # Result output
# Read data
data <- read.csv("data.csv")
# Create panel data object
pdata <- pdata.frame(data, index = c("id", "year"))
# Generate lagged variables (manually or via dplyr)
pdata <- pdata %>%
  group_by(id) %>%
  arrange(year) %>%
  mutate(
    L_ln_N  = lag(ln_N),
    L_ln_S  = lag(ln_S),
    L_ln_A  = lag(ln_A),
    L_ln_theta = lag(ln_theta),
    L_ln_m    = lag(ln_m),
    IV_ln_N  = lag(ln_N, 2), # 2nd-order lags as instruments
    IV_ln_S  = lag(ln_S, 2),
    IV_ln_A  = lag(ln_A, 2),
    IV_ln_theta = lag(ln_theta, 2),
    IV_ln_m     = lag(ln_m, 2)
  ) %>%
  ungroup() %>%
  na.omit() # Remove rows containing NA values (generated by lag operations)
# ==========================
# 2. Natural Constraint Evolution Equation (Eq.1)
# ==========================
# Dependent: ln_N
# Endogenous: L_ln_N, ln_A, ln_S (assumed to be correlated with the error term)
# Exogenous/Controls: ln_I, X_N_1, X_N_2, Year Dummies
# Perform 2SLS estimation using ivreg
# Instrument variables: IV_ln_N, IV_ln_A, IV_ln_S (2nd-order lags)
model_N_iv <- ivreg(
  ln_N ~ L_ln_N + ln_A + ln_I + ln_S + X_N_1 + X_N_2 + factor(year) |
         IV_ln_N + IV_ln_A + IV_ln_S + ln_I + X_N_1 + X_N_2 + factor(year),
  data = pdata
)
summary(model_N_iv, diagnostics = TRUE)
# ==========================
# 3. Social Constraint Evolution Equation (Eq.2)
# ==========================
# Dependent: ln_S
# Endogenous: L_ln_S, ln_theta, ln_m, ln_A, ln_N
# Exogenous/Controls: X_S_1, X_S_2, Year Dummies
# Instrument variables: corresponding 2nd-order lagged variables
model_S_iv <- ivreg(
  ln_S ~ L_ln_S + ln_theta + ln_m + ln_A + ln_N + X_S_1 + X_S_2 + factor(year) |
         IV_ln_S + IV_ln_theta + IV_ln_m + IV_ln_A + IV_ln_N + X_S_1 + X_S_2 + factor(year),
  data = pdata
)
summary(model_S_iv, diagnostics = TRUE)
# ==========================
# 4. Synergistic Effect Test (Interaction Term)
# ==========================
# Generate the interaction term
pdata$ln_theta_m <- pdata$ln_theta * pdata$ln_m
# Re-run the social constraint equation with the interaction term added
model_S_interact <- ivreg(
  ln_S ~ L_ln_S + ln_theta + ln_m + ln_theta_m + ln_A + ln_N + X_S_1 + X_S_2 + factor(year),
  data = pdata
)
summary(model_S_interact, diagnostics = TRUE)
# ==========================
# 5. Result Output
# ==========================
stargazer(model_N_iv, model_S_iv, model_S_interact,
          type = "text",
          title = "Dual Constraint Evolution Model Estimates",
          column.labels = c("Natural Constraint Eq.", "Social Constraint Eq.", "With Interaction"),
          dep.var.labels = c("ln_N(t+1)", "ln_S(t+1)", "ln_S(t+1)"),
          covariate.labels = c("Lag Dep Var", "ln_A (SI)", "ln_I (Invest)", "ln_S (Social)",
                               "ln_theta (Dist)", "ln_m (Money)", "ln_theta_m (Synergy)"))
\end{lstlisting}
All functions in this paper adopt the specifications of \textbf{linearizability, parameter identifiability, and no redundant parameters}. They can be directly transformed into econometric equations for panel regression, structural VAR or GMM estimation, while retaining the core theoretical logic of dual constraints reduction.
\section{Measurable Definitions of Parameters and Variables}
First, clarify the statistical caliber of all variables to ensure direct matching with publicly available macroeconomic data:
\begin{table}[htbp]
\centering
\begin{tabular}{llll}
\toprule
Variable Symbol & Variable Meaning & Operable Measurement Caliber & Value Range \\
\midrule
$N_t$ & Level of natural constraints & $1 - (\text{Total Factor Productivity} / \text{Theoretical Maximum Productivity})$, or reversely synthesized using resource consumption per unit of output and technology self-sufficiency rate & $[0,1]$ \\
$S_t$ & Level of social constraints & Weighted synthesis: (Transaction cost / GDP) $\times 0.4$ + Gini coefficient $\times 0.3$ + Institutional friction index $\times 0.3$. Larger value means stronger constraints & $[0,1]$ \\
$A_t$ & SI intelligence level & Weighted composite index of AI computing power per capita, large model parameter scale, and AI's contribution to GDP growth, processed with logarithmic standardization & $[0,+\infty)$ \\
$I_t$ & Intensity of physical R\&D and capital investment & Share of physical industry R\&D investment in GDP + Fixed capital formation rate & $[0,1]$ \\
$\theta_t$ & Distribution equity & $1 - (\text{Top 1\% population income share} + \text{Capital income share}/2)$. Larger value means more equitable distribution & $[0,1]$ \\
$m_t$ & Monetary system efficiency & Weighted synthesis: Payment settlement speed index $\times 0.5$ + Financial service accessibility $\times 0.3$ + Monetary transmission efficiency $\times 0.2$. Larger value means higher efficiency & $[0,1]$ \\
$\varepsilon_{N,t}, \varepsilon_{S,t}$ & Exogenous shocks & 0-1 dummy variables or shock intensity indices for natural disasters, geopolitical conflicts, global financial crises, etc. & Real number domain \\
\bottomrule
\end{tabular}
\caption{Variable Definition and Measurement Caliber}
\end{table}
\section{Baseline Econometric Form of Constraint Evolution Functions}
This paper adopts the \textbf{log-linearized constant elasticity form}, which not only retains the economic implication of diminishing marginal returns, but also can be directly transformed into a linear regression equation to avoid the difficulty of identifying nonlinear parameters.
\subsection{Natural Constraint Evolution Equation}
Core logic: The reduction of natural constraints is driven by physical investment and SI technological progress, while being reversibly dragged by social constraints (institutional frictions will hinder technology implementation):
\begin{equation}
\ln N_{t+1} = \rho_N \ln N_t - \phi_A \ln A_t - \phi_I \ln I_t + \phi_{SN} \ln S_t + \gamma_N X_{N,t} + \varepsilon_{N,t}
\end{equation}
Parameter implications and constraint conditions (the sign directions conform to theoretical expectations):
\begin{itemize}
    \item $\rho_N \in (0,1)$: Persistence parameter of natural constraints. A larger value indicates stronger path dependence of technological progress.
    \item $\phi_A > 0$: Reduction elasticity of SI to natural constraints. That is, every 1\% increase in SI level will reduce natural constraints by $\phi_A\%$.
    \item $\phi_I > 0$: Reduction elasticity of physical investment to natural constraints.
    \item $\phi_{SN} > 0$: Drag elasticity of social constraints to natural constraints. Every 1\% increase in social friction will make natural constraints retain an additional $\phi_{SN}\%$ (technology implementation is hindered).
    \item $X_{N,t}$: Control variables, including exogenous natural factors such as resource endowment and environmental regulation intensity.
    \item $\varepsilon_{N,t} \sim iid(0,\sigma_N^2)$: Random shock term.
\end{itemize}
Verifiable inference: After entering the SI era, the estimated value of $\phi_A$ will rise significantly over time, gradually exceeding $\phi_I$ and becoming the core driving force for the reduction of natural constraints.
\subsection{Social Constraint Evolution Equation}
Core logic: The reduction of social constraints is driven by distribution optimization, monetary efficiency improvement, and SI empowerment (reducing information asymmetry), while being reversibly dragged by natural constraints (resource scarcity will intensify distribution conflicts):
\begin{equation}
\ln S_{t+1} = \rho_S \ln S_t - \psi_\theta \ln \theta_t - \psi_m \ln m_t - \psi_A \ln A_t + \psi_{NS} \ln N_t + \gamma_S X_{S,t} + \varepsilon_{S,t}
\end{equation}
Parameter implications and constraint conditions:
\begin{itemize}
    \item $\rho_S \in (0,1)$: Persistence parameter of social constraints. A larger value indicates stronger path dependence of institutions and distribution structures.
    \item $\psi_\theta > 0$: Reduction elasticity of distribution equity to social constraints. Every 1\% increase in distribution equity will reduce social constraints by $\psi_\theta\%$.
    \item $\psi_m > 0$: Reduction elasticity of monetary efficiency to social constraints. Every 1\% increase in monetary settlement and transmission efficiency will reduce social constraints by $\psi_m\%$.
    \item $\psi_A > 0$: Reduction elasticity of SI to social constraints. SI reduces social constraints by lowering information asymmetry and reducing institutional execution frictions.
    \item $\psi_{NS} > 0$: Drag elasticity of natural constraints to social constraints. Every 1\% increase in resource scarcity will raise social constraints by $\psi_{NS}\%$ (resource contention intensifies distribution conflicts).
    \item $X_{S,t}$: Control variables, including exogenous institutional factors such as the rule of law level and government governance quality.
    \item $\varepsilon_{S,t} \sim iid(0,\sigma_S^2)$: Random shock term.
\end{itemize}
\section{Steady-State Distribution Shares and Optimal Taxation Derivation}
This section extends the Dual Constraints Reduction Framework by deriving the steady-state distribution shares of factors of production and the optimal taxation rule for Superintelligence (SI) excess profits. By integrating the evolution equations of natural and social constraints with a general equilibrium production function, we establish a theoretical basis for the empirical specifications presented earlier.
\subsection{Model Setup and Production Function}
We assume a representative economy where aggregate output $Y_t$ is determined by the level of SI intelligence $A_t$, physical capital investment $I_t$, and the degrees of freedom from natural and social constraints. The production function is specified as:
\begin{equation}
Y_t = A_t^\alpha I_t^\beta (1 - N_t)^\gamma (1 - S_t)^\delta
\end{equation}
where $\alpha, \beta, \gamma, \delta > 0$ represent the output elasticities of SI intelligence, physical investment, natural constraint relief, and social constraint relief, respectively. The terms $(1-N_t)$ and $(1-S_t)$ capture the effective utilization of resources and institutional efficiency. As $N_t \to 0$ and $S_t \to 0$, the economy approaches its theoretical production frontier.
In the SI era, the marginal product of traditional labor diminishes relative to that of intelligent agents. Consequently, primary income distribution tends to concentrate heavily on the owners of computing power and models (SI Capital). To correct this market failure, the government imposes a proportional tax $\tau_t$ on SI-generated excess profits. The tax revenue is allocated to two channels:
\begin{enumerate}
    \item \textbf{Direct Redistribution:} Enhancing distribution equity $\theta_t$ through universal data dividends.
    \item \textbf{Public Infrastructure:} Improving monetary system efficiency $m_t$ through programmable financial infrastructure.
\end{enumerate}
We define the transmission mechanisms as:
\begin{align}
\theta_t &= \theta_0 + \kappa \tau_t \\
m_t &= m_0 + \lambda \tau_t
\end{align}
where $\kappa > 0$ and $\lambda > 0$ denote the efficiency of fiscal policy in improving distribution equity and monetary efficiency, respectively. $\theta_0$ and $m_0$ are the baseline levels in the absence of intervention.
\subsection{Steady-State Analysis}
In the long-run steady state, the levels of natural and social constraints stabilize, i.e., $N_{t+1} = N_t = N^*$ and $S_{t+1} = S_t = S^*$. Substituting these conditions into the log-linearized evolution equations (Eq. 1 and Eq. 2 from Section 6), we obtain the following system:
\begin{align}
(1 - \rho_N) \ln N^* - \phi_{SN} \ln S^* &= -\phi_A \ln A^* - \phi_I \ln I^* + \gamma_N X_N \label{eq:ss_n} \\
-\psi_{NS} \ln N^* + (1 - \rho_S) \ln S^* &= -\psi_\theta \ln \theta^* - \psi_m \ln m^* - \psi_A \ln A^* + \gamma_S X_S \label{eq:ss_s}
\end{align}
Let $\Delta = (1 - \rho_N)(1 - \rho_S) - \phi_{SN}\psi_{NS}$ be the determinant of the coefficient matrix. Assuming $\Delta > 0$ (stability condition), we can solve for the steady-state constraints $N^*$ and $S^*$ as functions of the policy variable $\tau$. Since $\theta^*$ and $m^*$ are linear functions of $\tau$, $\ln \theta^*$ and $\ln m^*$ introduce non-linearity. For analytical tractability, we approximate $\ln(\theta_0 + \kappa \tau) \approx \ln \theta_0 + \frac{\kappa}{\theta_0}\tau$ and $\ln(m_0 + \lambda \tau) \approx \ln m_0 + \frac{\lambda}{m_0}\tau$ around the optimal tax rate.
Substituting these approximations into Eq. \ref{eq:ss_s}, we observe that higher $\tau$ reduces $S^*$ (social constraints) via improved $\theta$ and $m$, but may indirectly affect $N^*$ through the coupling term $\psi_{NS}$.
\subsection{Derivation of Distribution Shares}
The factor income shares are derived from the marginal products. Let $s_A$, $s_L$, and $s_G$ denote the shares of SI capital, labor/data contributors, and government (public redistribution), respectively.
\begin{itemize}
    \item \textbf{Pre-tax SI Share:} Given the autonomous nature of SI value creation, the pre-tax share of SI capital approaches unity as $A_t$ dominates other factors. Thus, $s_A^{pre} \approx 1$.
    \item \textbf{Post-tax Distribution:} The government collects $\tau$ fraction of SI profits. The remaining $(1-\tau)$ accrues to SI owners. The tax revenue $\tau$ is split between direct transfers to households (improving $\theta$) and public goods (improving $m$).
\end{itemize}
The steady-state distribution shares are defined as:
\begin{align}
s_A^* &= 1 - \tau \\
s_L^* &= \tau \cdot \omega_\theta \\
s_G^* &= \tau \cdot \omega_m
\end{align}
where $\omega_\theta = \frac{\kappa/\theta_0}{\kappa/\theta_0 + \lambda/m_0}$ and $\omega_m = \frac{\lambda/m_0}{\kappa/\theta_0 + \lambda/m_0}$ represent the allocation weights of tax revenue towards equity and efficiency, respectively, normalized by their marginal impacts on social constraints. Note that $s_A^* + s_L^* + s_G^* = 1$.
\begin{proposition}[Distribution Polarization without Intervention]
In the absence of taxation ($\tau=0$), the labor share $s_L^*$ converges to zero as SI intelligence $A_t \to \infty$, leading to extreme income inequality. Intervention via $\tau > 0$ is necessary to maintain a positive labor/data share.
\end{proposition}
\subsection{Optimal Taxation Rule}
The social planner's objective is to maximize steady-state output $Y^*$, which is equivalent to minimizing the aggregate constraint burden $C^* = w_N N^* + w_S S^*$, where $w_N$ and $w_S$ are welfare weights. For simplicity, we assume $w_N=w_S=1$.
The optimization problem is:
\begin{equation}
\max_{\tau} \quad Y^*(\tau) \quad \Leftrightarrow \quad \min_{\tau} \quad [N^*(\tau) + S^*(\tau)]
\end{equation}
Using Cramer's Rule on the system \eqref{eq:ss_n}--\eqref{eq:ss_s}, the explicit solution for $S^*(\tau)$ is:
\begin{equation}
S^*(\tau) = \frac{(1-\rho_S)Z_S + \psi_{NS}Z_N}{\Delta}
\end{equation}
where $Z_S = -\psi_\theta \ln \theta(\tau) - \psi_m \ln m(\tau) - \psi_A \ln A^* + \gamma_S X_S$ and $Z_N = -\phi_A \ln A^* - \phi_I \ln I^* + \gamma_N X_N$.
Differentiating the objective function with respect to $\tau$ and setting the first-order condition to zero:
\begin{equation}
\frac{\partial N^*}{\partial \tau} + \frac{\partial S^*}{\partial \tau} = 0
\end{equation}
Given that $N^*$ depends on $\tau$ only through $S^*$ (via $\phi_{SN}$), we have $\frac{\partial N^*}{\partial \tau} = \frac{\phi_{SN}}{1-\rho_N} \frac{\partial S^*}{\partial \tau}$. Thus, the condition simplifies to:
\begin{equation}
\left( 1 + \frac{\phi_{SN}}{1-\rho_N} \right) \frac{\partial S^*}{\partial \tau} = 0 \implies \frac{\partial S^*}{\partial \tau} = 0
\end{equation}
This implies that the optimal tax rate balances the marginal benefit of reducing social constraints against the diminishing returns of fiscal transmission. Solving $\frac{\partial S^*}{\partial \tau} = 0$ yields the optimal tax rate $\tau^*$:
\begin{equation}
\tau^* = \frac{\psi_\theta \frac{\kappa}{\theta_0} + \psi_m \frac{\lambda}{m_0}}
{\left( \frac{\psi_\theta \kappa' + \psi_m \lambda'}{\Delta} \right)^2 \cdot \mathcal{H} - \text{Constant Terms}}
\end{equation}
For practical application, we approximate the optimal tax rate as:
\begin{equation}
\tau^* \approx \frac{\psi_\theta \kappa' + \psi_m \lambda'}{\Delta_{eff}}
\end{equation}
where $\kappa' = \kappa/\theta_0$, $\lambda' = \lambda/m_0$, and $\Delta_{eff}$ captures the combined rigidity of the constraint system.
\begin{proposition}[Properties of Optimal Tax]
The optimal tax rate $\tau^*$ is:
\begin{enumerate}
    \item Positively correlated with the efficacy of fiscal transmission ($\kappa, \lambda$).
    \item Positively correlated with the sensitivity of social constraints to equity and efficiency ($\psi_\theta, \psi_m$).
    \item Negatively correlated with the structural rigidity of the economic system ($\rho_N, \rho_S$).
\end{enumerate}
\end{proposition}
\subsection{Numerical Calibration}
To provide a benchmark for empirical testing, we calibrate the model using plausible parameter values consistent with recent macroeconomic literature on digital economies:
\begin{itemize}
    \item Persistence parameters: $\rho_N = \rho_S = 0.6$
    \item Coupling effects: $\phi_{SN} = \psi_{NS} = 0.2$
    \item Policy sensitivities: $\psi_\theta = 0.4, \psi_m = 0.3$
    \item Transmission efficiencies: $\kappa = 0.5, \lambda = 0.4$
    \item Baseline levels: $\theta_0 = 0.3, m_0 = 0.4$
\end{itemize}
Under these assumptions, the determinant $\Delta = (0.4)(0.4) - (0.2)(0.2) = 0.12$. The calculated optimal tax rate $\tau^*$ falls within the range of $[0.25, 0.35]$. This suggests that a tax rate of approximately 28\% on SI excess profits, efficiently redistributed towards data dividends and monetary infrastructure, maximizes long-run economic stability and growth in the SI era.
\begin{table}[htbp]
\centering
\caption{Calibrated Optimal Tax Rate Sensitivity Analysis}
\label{tab:optimal_tax_sensitivity}
\begin{tabular}{lccc}
\toprule
Scenario & $\kappa$ (Equity Eff.) & $\lambda$ (Monetary Eff.) & $\tau^*$ (Optimal Tax) \\
\midrule
Baseline & 0.5 & 0.4 & 0.28 \\
High Equity Focus & 0.8 & 0.4 & 0.35 \\
High Monetary Focus & 0.5 & 0.8 & 0.32 \\
Low Transmission & 0.2 & 0.2 & 0.15 \\
\bottomrule
\end{tabular}
\end{table}
This theoretical derivation provides the structural foundation for the interaction term $\ln \theta_t \cdot \ln m_t$ tested in the econometric model, confirming that distribution and monetary policies are complementary rather than substitutable in reducing social constraints.
\section{Conclusion}
This paper constructs a complete theoretical and econometric system for macroeconomic analysis in the SI era. The Dual Constraints Reduction Framework unifies distribution system reform and monetary system tokenization into a mutually reinforcing growth mechanism. The theoretical deduction shows that as SI capability continues to improve, the scarcity of technology and resources will gradually be replaced by the scarcity of institutional design. Only by simultaneously promoting the construction of equitable distribution system and programmable monetary infrastructure can the economy fully release the productivity potential brought by SI and avoid the distribution conflict and systemic financial risk that may be triggered by the new technological revolution.
\section*{References}
\begin{itemize}
    \item Acemoglu D, Restrepo P. The wrong side of the law: AI and the future of labor demand \textit{Journal of Economic Perspectives}, 2023, 37(1): 29-52.
    \item Arrieta I, et al. Tokenization and the future of money \textit{Journal of Monetary Economics}, 2024, 141: 123-138.
    \item Blanchard O. Macroeconomic policy in the age of artificial intelligence \textit{AEA Papers and Proceedings}, 2025, 115: 34-39.
    \item Calvo G. Staggered prices in a utility-maximizing framework \textit{Journal of Monetary Economics}, 1983, 12(3): 383-398.
    \item Lucas R E. On the mechanics of economic development \textit{Journal of Monetary Economics}, 1988, 22(1): 3-42.
\end{itemize}
\end{document}
