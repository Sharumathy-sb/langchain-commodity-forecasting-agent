# Autonomous LangChain Agent for Commodity Price Forecasting

## Project Overview
Procurement teams heavily rely on raw commodities (such as Copper, Aluminum, and Crude Oil) where market prices fluctuate daily due to macroeconomic events. This project demonstrates a low-code/no-code **LangChain AI Agent Architecture** built via visual orchestration platforms (Flowise/Langflow). The agent autonomously connects live financial market API feeds to a Large Language Model (LLM) to deliver real-time, data-backed forecasting insights and hedging recommendations.

## LangChain Agent Architecture Blueprint
The workflow leverages the standard **ReAct (Reasoning and Acting)** framework loop to execute data-driven forecasting:

1. **User Request Processing:** The agent receives a targeted prompt (e.g., *“Analyze the current pricing trajectory for LME Copper and provide a 30-day forecast”*).
2. **Dynamic Tool Calling (Data Ingestion):** The `LangChain Agent` invokes an external API connector / Web Scraper component to pull raw, live daily closing spot prices directly from global commodity exchanges.
3. **Contextual Text Generation (Prompt Engineering):** A custom structured `System Prompt Template` instructs the LLM to process the raw data vectors using economic indicators (e.g., supply deficits, inventory levels, moving averages).
4. **Execution Engine:** An advanced LLM (GPT-4o/Claude) synthesizes the numerical trend lines with current market sentiment to generate a final procurement playbook.

## Strategic Prompt Framework Implemented
The agent utilizes specialized grounding rules to ensure mathematical and strategic accuracy:
* **Trend Analysis:** Instructed to look at sequential pricing points to calculate historical volatility percentages.
* **Sourcing Advisory Routing:** Programmed to output definitive procurement actions: **"BUY/LOCK PRICES"** if an upward trend is validated, or **"WAIT/SPOT BUY"** if the market shows oversupply markers.

## Deliverables
* `agent_flow_configuration.json`: The modular LangChain blueprint file containing node mappings, temperature settings, and tool schemas.
