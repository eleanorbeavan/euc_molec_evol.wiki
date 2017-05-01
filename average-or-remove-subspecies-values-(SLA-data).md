Welcome to the euc_molec_evol wiki!

## install libraries 
library(plyr)

## read in tables

sla = readRDS("sla_subsp")

sla_data_clean = data.frame(accepted_name = "", mean_SLA = "")

sla[1]
# species averaged
# https://www.anbg.gov.au/cpbr/cd-keys/euclid3/euclidsample/html/Angophora_costata_subsp._euryphylla.htm

test = mean(sla2$SLA[sla2$no_subsp=="Angophora costata"])
sla_data_clean = data.frame(accepted_name = "Angophora costata", mean_SLA = test)


sla[2]
# species averaged
# http://eflora.nt.gov.au/factsheet?id=22351

test = mean(mean_SLA$SLA[mean_SLA$no_subsp=="Corymbia eremaea"])

sla_data_clean = rbind(sla_data_clean, c("Corymbia eremaea", test))
