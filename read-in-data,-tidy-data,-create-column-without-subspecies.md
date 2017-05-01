# read in data frame and make sure data value column is numeric

sla_wallis = read.csv("sla_wallis.csv")
sla_wallis = sla_wallis[ ,c(2,3,14)]
sla_wallis[,c(3)] = as.numeric(as.character(sla_wallis[,c(3)]))

# take the mean of species with multiple values (no multiple values in height dataset)
# save as CSV file

sla2 = ddply(sla_wallis, .(accepted_name), summarize, SLA = mean(mean_SLA))
write.csv(sla2, file = "mean_SLA.csv")

# remove subspecies from ALL datasets

## SLA data
#----------

# set up a function to remove subspecies from each row
get_sp_name1 = function(x){
  # e.g. turn this: "Eucalyptus falcata var. ecostata" into this: "Eucalyptus falcata"  
  
  if(is.na(x)){ return(NA) }
  
  a = strsplit(x, split = " ")[[1]][c(1,2)]
  sp_name1 = paste(a[1], a[2], sep = " ")
  return(sp_name1)
  
}

x = (sla2[,c(1)])

sla2$no_subsp = sapply(as.character(sla2[,c(1)]), get_sp_name1)

# use "table" to create new dataframe just with subspecies
  t1 = table(sla2$no_subsp)
  head(t1)
  e1 = subset(t1, t1>=2)
  head(e1)
  saveRDS(e1, file="sla_subsp")
 