# Departmental_Store_finaldata
*Find the highest sales in each store type on Holiday season:*
df_final[df_final["Holiday"]==True].groupby("Type").Weekly_Sales.max()

*What is the highest sales of each depeartment when the unemployment factor is greater than 7:*
Weekly_Sales.mean()--> as we have multiple datas in each Dept 
df_final[df_final["Unemployment"]>7].groupby("Dept").Weekly_Sales.mean().sort_values(ascending=False)

*Aggregate net sales for each department in month wise:*
df_final.groupby(["Dept",df_final["Date"].dt.month]).Weekly_Sales.sum()
