Welcome to the ustm_resiliency wiki! This repository contains a CUBE Model to measure the disruptions associated with losing highway links in the Utah Statewide Model Network.

## Table of Contents
- [[Home]] (this page)
- [[Background]]
- [[Setup]]
- [[Inputs Folder]]
- [[Parameters]]
- [[Outputs Folder]]
- [[Creating and Running Scenarios]]

## Model Flow
![Model Layout](https://dl.boxcloud.com/d/1/b1!5FRze9b_uI94H0hXZmhFA2AC3tZSDgVa3V6pDw_p00zfYWtmu8M77kpJrQg8I2A_xyg4b6hVxk8qp8wsm-zpvhfY-TV80zo1ALg2jTr3W8aTePRbwgsnKLsjdfg8oq4VxcEgE0DQ5ms82me4-zgfMPluf7xIv7zC5M3YPVKrZ1ymERt_BQUKtcXmCNTXnzLB3tD3AE6Dw9DhAXr56zVentxHIgFPi3LdHrbfnwmzbnEAuOb5pcx6SU0f_ENUBS0OMJry3MAM3OM92phC4k1TtkfCx6QdENjv5xYYnGQsdGJgFi83lv3ODnGsSD3Yzf3_Xgfiuv4evoAAkUqzUZ9NX7bOQUklcaExwtIpIx8b-YN8rJiYFXoAyAntV1lvoH3dlX8zkhSj-6WzSXwafAOkJ8bdQPBOfXOoC4cVMuCCSqN0huL4vk1MowTfZwc3GkC95lqqVYkoArqcsVhEBShgxRp8rYBqh61NXuXEGraVSH8ei1r_XIUrKQqTdW2_gT6OcfNeJ2WTmhY6G2AgVAeRi8aGXz27XOc8nKIAloAxN3_G3ls1XW6GTzi5m-V1kGBvNAbwVvdZg3ylXXtItQ6vSBtf_yhCosxzdxgTR2JYDto3gbF1UENS-RMvuNu0ag9UKHSZKfWVghfJs0FccRPHjsp8HvhS1BPL_g2MIorXZl7Yd0Mcc5Vh9qUcCeZTLM--LFt8RRYMPyBOW_NWN2swughbl2LBgQELvNsSYn5Al0Jyqoj8aYHPfZAoTV3oV_2lOzY4PwZa4yBbyItg9c7dmcIzy6Y-hKq8fCX_lOt4ZbX0Eu1S_hY4L_YGJi7GsuPsy1LnZm-9mvMSSc6SRYUaoCAX-6zyR36wIvkv7FaEEBNZvfh8tkOCGpH0hcDSSDFRWFlCrNqoqyv4OE32UpWEBL1TmaNuWqxusynnTp_qdleS0ibbwfxtld0nfmGXCfRs__k3bNIqdpv7NvYe7jbwAYzTvtr8A0ETJ0CKMBO2qWMsQsM78Q7d1CKYdQvPiq2aJF6W6cRJJemARdD7IaED8JZQ11WHLDMMuy7B3yS4HBfUGuUY4KbS_rm_MPmjsOalbWMzkHYWnFm8nPOZUvBOmoaDi5gQ4UcD2gsr2UKVTJk3JRIYZyJ7rhZdan3_hMg6ttFBbqjj9MfH5lU7w8p9F6RMT0nm2w9RbcPUNS8TesCNpuvqVfKYFO3V7PmQxie51yC2c44a6Abm3e_CZq4_9NC9l4vDUldJ6_EOSlQGoR7s_WgOectwGf09ME7x3wWi3mTCtzoMjpPex-I108oFOdzgv5NXLgUo-pejaCyUzTojy2fEbpymTOHiIj8Ih6jkB-XRtVKPk7vm1b_W3_ZCNa7Q1zSY2ONwXtLmxfuvLgs./download)

The model framework (shown above) is designed to capture the utility-based accessibility for a particular origin zone and trip purpose. The model begins with a travel time skim procedure to determine the congested travel time from zone to zone by auto (i.e., ), as well as the shortest network distance (i.e.,) for non-motorized modes using the USTM network. The transit travel time skim is fixed, assuming that transit infrastructure would not be affected by changes to the highway network, thus is held fixed. With the travel time and distance for all modes, the model computes mode choice utility values, destination choice utilities, and corresponding assigned trips. These trips are then used to compute a congested highway network and the related cost of travel time change of the closure.