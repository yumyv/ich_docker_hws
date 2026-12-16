ICH Docker hws.

Результат выполнения команды

```bash
aws ec2 describe-security-groups --group-ids sg-0f0d6d18155960699 --query "SecurityGroups[*].IpPermissions" --output json --no-cli-pager
```

```json
[
    [
        {
            "IpProtocol": "tcp",
            "FromPort": 22,
            "ToPort": 22,
            "UserIdGroupPairs": [],
            "IpRanges": [
                {
                    "Description": "SSH My IP",
                    "CidrIp": "93.133.162.54/32"
                }
            ],
            "Ipv6Ranges": [],
            "PrefixListIds": []
        },
        {
            "IpProtocol": "tcp",
            "FromPort": 3306,
            "ToPort": 3306,
            "UserIdGroupPairs": [],
            "IpRanges": [
                {
                    "Description": "mysql",
                    "CidrIp": "0.0.0.0/0"
                }
            ],
            "Ipv6Ranges": [],
            "PrefixListIds": []
        },
        {
            "IpProtocol": "tcp",
            "FromPort": 443,
            "ToPort": 443,
            "UserIdGroupPairs": [],
            "IpRanges": [
                {
                    "Description": "https",
                    "CidrIp": "0.0.0.0/0"
                }
            ],
            "Ipv6Ranges": [],
            "PrefixListIds": []
        }
    ]
]
```

Использованные команды:

Создание Security Group:

```bash
aws ec2 create-security-group --group-name 200226-wdm-yurii-sg --description "Security Group for MySQL and HTTPS and SSH" --vpc-id vpc-0c6776c3f90eb2086
```

Добавление MySQL:

```bash
aws ec2 authorize-security-group-ingress --group-id sg-0f0d6d18155960699 --ip-permissions "IpProtocol=tcp,FromPort=3306,ToPort=3306,IpRanges=[{CidrIp=0.0.0.0/0,Description=mysql}]"
```

Добавление HTTPS:

```bash
aws ec2 authorize-security-group-ingress --group-id sg-0f0d6d18155960699 --ip-permissions "IpProtocol=tcp,FromPort=443,ToPort=443,IpRanges=[{CidrIp=0.0.0.0/0,Description=https}]"
```

Удаление Security Group

```bash
aws ec2 delete-security-group --group-id sg-0f0d6d18155960699
```

```json
{
    "Return": true,
    "GroupId": "sg-0f0d6d18155960699"
}
```
