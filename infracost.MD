```
$ infracost breakdown --path .
INFO Autodetected 1 Terraform project across 1 root module
INFO Found Terraform project main at directory . using Terraform var files vars.tfvars

Project: main

 Name                                                 Monthly Qty  Unit   Monthly Cost   
                                                                                         
 module.gke_cluster.google_container_cluster.this                                        
 └─ Cluster management fee                                    730  hours        $73.00   
                                                                                         
 module.gke_cluster.google_container_node_pool.this                                      
 ├─ Instance usage (Linux/UNIX, on-demand, g1-small)        1,460  hours        $26.27   
 └─ Standard provisioned storage (pd-standard)                200  GB            $8.00   
                                                                                         
 OVERALL TOTAL                                                                $107.27 

*Usage costs can be estimated by updating Infracost Cloud settings, see docs for other options.

──────────────────────────────────
2 cloud resources were detected:
∙ 2 were estimated

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━┳━━━━━━━━━━━━┓
┃ Project                                            ┃ Baseline cost ┃ Usage cost* ┃ Total cost ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╋━━━━━━━━━━━━━━━╋━━━━━━━━━━━━━╋━━━━━━━━━━━━┫
┃ main                                               ┃          $107 ┃           - ┃       $107 ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━┻━━━━━━━━━━━━┛
```
