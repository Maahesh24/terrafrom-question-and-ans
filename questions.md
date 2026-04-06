Terraform Question and ans

Q1  When terraform apply fails midway, first review the error in the terminal, check which resources were created using terraform state list or the cloud console, then run terraform plan to verify the current state. Fix the error, and re-run terraform apply. Terraform will reconcile and safely continue without breaking existing infrastructure.”


Ans   : When terraform apply fails midway, first review the error in the terminal, check which resources were created using terraform state list or the cloud console, then run terraform plan to verify the current state. Fix the error, and re-run terraform apply. Terraform will reconcile and safely continue without breaking existing infrastructure.”


Q. “If the Terraform state file is corrupted, first restore it from terraform.tfstate.backup and validate using terraform state list. If recovery fails, re-import existing resources using terraform import. Always verify with terraform plan before applying changes.”

ANS “If the Terraform state file is corrupted, first restore it from terraform.tfstate.backup and validate using terraform state list. If recovery fails, re-import existing resources using terraform import. Always verify with terraform plan before applying changes.”



Q “If the state file is deleted, first restore from terraform.tfstate.backup and validate with terraform state list. If resources are missing, re-import them using terraform import. For remote backends like S3 or Azure Blob, restore from versioned snapshots. Finally, run terraform plan to confirm consistency before applying.”



Ans. : “If the state file is deleted, first restore from terraform.tfstate.backup and validate with terraform state list. If resources are missing, re-import them using terraform import. For remote backends like S3 or Azure Blob, restore from versioned snapshots. Finally, run terraform plan to confirm consistency before applying.”

(“If the state file is deleted, restore from terraform.tfstate.backup. Validate with terraform state list. Re-import missing resources using terraform import, or restore from remote backend snapshots. Finally, run terraform plan to confirm before applying.”)

