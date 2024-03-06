Welcome to the sigmanaut-mining-pool-ui wiki!

ROADMAP
1. Multi-User UI Application
The goal here is to host the app and allow users to "log" onto the website, with their mining address, and access the relevant information for their rigs and pool stats. 
2. More Plots! 
- 2.1 Block Found display and notification
- 2.2 Feedback response plot with effort. Idea is to plot the average effort based on the number of blocks found, for example if we have block found from b0 to bn we would take the average of the blocks from b0 to bn where n is current block and then plot these results. So for block 2 or b1 we average b0 and b1 plot that at x1, block 3 average b0 to b2 and plot on x2. This will give a feedback response type of plot and see if our pool is over or undershooting blocks given users better idea of the pools overall effort. For example if our pool effort is say 3, in theory the pools would undershoot and find the next few blocks a lot sooner and will less effort. not a predictive tool just gives user another data point to visualize. 
3. Reformating of UI as needed
4. Integration of blockchain data, ephemeral token, so as to replace from hosted API from the pool, thus decentralizing the pool data itself. 