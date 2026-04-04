# The-98-Strategy-Lean-Inventory-Simulation
I took the SARIMA model from my SARIMA V Prophet Forecast to simulate a real world inventory event. By optimizing lead times, starting inventory, and safety buffers we were able to achieve a 98% service level for our customers while minimizing excess inventory on hand.

<img width="847" height="673" alt="image" src="https://github.com/user-attachments/assets/8e0fd935-d2c3-4ce9-ada5-dbfc4f674508" /> <br>

The top line graph depicts inventory level changes over time and notates a “triangle” every time an order is placed. We can see that inventory remains stable beyond that initial stockout during the first week. This is confirmed by the bar chart below showing demand units. The 2 unmet demand days being marked by orange bars. 

## Finished Product ##
Click [here](https://www.kaggle.com/code/marissan/the-98-strategy-lean-inventory-simulation-s1-i1) to read the Kaggle Notebook that details each step of the process and contains the full deliverables! <br>
<br>
**Deliverables**
- An ordering policy that balances fixed variables (7 day lead time) with flexible variables (starting inventory, safety buffer, routine checks) for optimal inventory on hand and service level 

## Programs ##
- Python
- Copilot/Gemini
    - Used as learning aids w/ code debug, proper process structure, and exploration
 
## Goals ##
The goal of this project was to design and evaluate an inventory ordering policy that minimizes stockouts while avoiding excess inventory, under a fixed 7‑day lead time and variable demand.  [SARIMA v Prophet](https://github.com/Marissa-the-Analyst/SARIMA-v-Prophet-Inventory-Forecast).

## Data Source Info ##
In this case, I chose the [Store Item Demand Challenge dataset](https://www.kaggle.com/competitions/demand-forecasting-kernels-only) from 8 years ago as it's supposed to be friendly for beginners and is already clean! 

## Opportunities ##
As a supply chain employee, we often utilize different “ship units” that our product is sent out on trucks in. For example, a box of doorknobs that we sell 1 by 1, might arrive at the warehouse in a box 6 and have a shipping output of 6. Therefore, when the store orders, they could be only able to order in quantities of 6. This small variable is a realistic expectation for the supply chain and adding it in would have made the analysis more robust for handling those edge cases. 

## Reflection ##
I felt a LOT more confident working on this project than prior. I enjoyed seeing how different variables impacted operational efficiency and service levels. My overall understanding of Python gets better and better with each project as well.  

 



