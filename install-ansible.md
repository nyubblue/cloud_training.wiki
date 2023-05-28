curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py --user
python3 -m pip install --user ansible
ansible --version
python3 -m pip show ansible
pip3 install awscli --upgrade --user
touch inventory
echo [all] > inventory
aws ec2 describe-instances --region us-east-1 \
\
 	   --query 'Reservations[*].Instances[*].PublicIpAddress' \
      --filters "Name=tag:Project,Values=udacity" \
      --output text >> inventory
	  
ansible-playbook main-remote.yml -i inventory --private-key udacityKeyPair.pem