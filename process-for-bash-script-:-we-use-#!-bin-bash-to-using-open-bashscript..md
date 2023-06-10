#!/bin/bash

stack_names=("stack1" "stack2" "stack3")

for stack_name in "${stack_names[@]}"; do
  echo "Retrieving resources for stack: $stack_name"
  aws cloudformation describe-stack-resources --stack-name "$stack_name"
done