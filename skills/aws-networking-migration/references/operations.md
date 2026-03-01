# AWS Networking Migration - Operations Reference

Comprehensive CLI commands and operational reference for VMware-to-AWS network migration.

---

## VPC CLI Commands

### VPC Lifecycle

```bash
# Create VPC with DNS settings
aws ec2 create-vpc \
  --cidr-block 10.1.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=Production-VPC},{Key=Environment,Value=production},{Key=MigrationSource,Value=vmware-dc1}]'

# Enable DNS hostnames (required for many AWS services)
aws ec2 modify-vpc-attribute --vpc-id vpc-xxx --enable-dns-hostnames '{"Value":true}'

# Enable DNS support
aws ec2 modify-vpc-attribute --vpc-id vpc-xxx --enable-dns-support '{"Value":true}'

# Add secondary CIDR block (expand VPC)
aws ec2 associate-vpc-cidr-block --vpc-id vpc-xxx --cidr-block 10.2.0.0/16

# Describe VPC
aws ec2 describe-vpcs --vpc-ids vpc-xxx \
  --query 'Vpcs[0].{ID:VpcId,CIDR:CidrBlock,State:State,DNS:EnableDnsHostnames}'

# Delete VPC (must remove all dependencies first)
aws ec2 delete-vpc --vpc-id vpc-xxx
```

### Subnet Operations

```bash
# Create subnet
aws ec2 create-subnet \
  --vpc-id vpc-xxx \
  --cidr-block 10.1.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-app-1a},{Key=Tier,Value=private}]'

# Enable auto-assign public IP (public subnets only)
aws ec2 modify-subnet-attribute --subnet-id subnet-xxx --map-public-ip-on-launch

# List all subnets in a VPC
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-xxx \
  --query 'Subnets[*].{ID:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone,AvailableIPs:AvailableIpAddressCount,Public:MapPublicIpOnLaunch}' \
  --output table

# Check available IPs in subnet
aws ec2 describe-subnets --subnet-ids subnet-xxx \
  --query 'Subnets[0].AvailableIpAddressCount'

# Delete subnet
aws ec2 delete-subnet --subnet-id subnet-xxx
```

### Internet Gateway

```bash
# Create and attach Internet Gateway
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=prod-igw}]'

aws ec2 attach-internet-gateway --internet-gateway-id igw-xxx --vpc-id vpc-xxx

# Describe Internet Gateways
aws ec2 describe-internet-gateways \
  --filters Name=attachment.vpc-id,Values=vpc-xxx

# Detach and delete
aws ec2 detach-internet-gateway --internet-gateway-id igw-xxx --vpc-id vpc-xxx
aws ec2 delete-internet-gateway --internet-gateway-id igw-xxx
```

### NAT Gateway

```bash
# Allocate Elastic IP for NAT Gateway
aws ec2 allocate-address --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=nat-gw-eip-1a}]'

# Create NAT Gateway in public subnet
aws ec2 create-nat-gateway \
  --subnet-id subnet-public-1a \
  --allocation-id eipalloc-xxx \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=nat-gw-1a}]'

# Describe NAT Gateways
aws ec2 describe-nat-gateways \
  --filter Name=vpc-id,Values=vpc-xxx \
  --query 'NatGateways[*].{ID:NatGatewayId,State:State,SubnetId:SubnetId,PublicIP:NatGatewayAddresses[0].PublicIp}' \
  --output table

# Delete NAT Gateway
aws ec2 delete-nat-gateway --nat-gateway-id nat-xxx
```

### Route Tables

```bash
# Create route table
aws ec2 create-route-table --vpc-id vpc-xxx \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=private-rt-1a}]'

# Add routes
aws ec2 create-route --route-table-id rtb-xxx --destination-cidr-block 0.0.0.0/0 --gateway-id igw-xxx
aws ec2 create-route --route-table-id rtb-xxx --destination-cidr-block 0.0.0.0/0 --nat-gateway-id nat-xxx
aws ec2 create-route --route-table-id rtb-xxx --destination-cidr-block 10.0.0.0/8 --transit-gateway-id tgw-xxx

# Associate route table with subnet
aws ec2 associate-route-table --route-table-id rtb-xxx --subnet-id subnet-xxx

# Describe routes in a route table
aws ec2 describe-route-tables --route-table-ids rtb-xxx \
  --query 'RouteTables[0].Routes[*].{Dest:DestinationCidrBlock,GW:GatewayId,NAT:NatGatewayId,TGW:TransitGatewayId,State:State}' \
  --output table

# Replace route (update existing)
aws ec2 replace-route --route-table-id rtb-xxx --destination-cidr-block 0.0.0.0/0 --nat-gateway-id nat-new-xxx

# Delete route
aws ec2 delete-route --route-table-id rtb-xxx --destination-cidr-block 10.100.0.0/16

# List all route tables in VPC
aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-xxx \
  --query 'RouteTables[*].{ID:RouteTableId,Name:Tags[?Key==`Name`].Value|[0],Routes:length(Routes),Associations:length(Associations)}' \
  --output table
```

---

## Security Group CLI Commands

```bash
# Create security group
aws ec2 create-security-group \
  --group-name web-tier-sg \
  --description "Security group for web tier - migrated from VMware VLAN 100 port group" \
  --vpc-id vpc-xxx \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=web-tier-sg},{Key=Tier,Value=web},{Key=MigratedFrom,Value=VLAN-100-WebServers}]'

# Add inbound rule - CIDR based
aws ec2 authorize-security-group-ingress --group-id sg-xxx \
  --ip-permissions '[
    {"IpProtocol":"tcp","FromPort":443,"ToPort":443,"IpRanges":[{"CidrIp":"0.0.0.0/0","Description":"HTTPS from internet"}]},
    {"IpProtocol":"tcp","FromPort":80,"ToPort":80,"IpRanges":[{"CidrIp":"0.0.0.0/0","Description":"HTTP from internet"}]}
  ]'

# Add inbound rule - Security Group reference
aws ec2 authorize-security-group-ingress --group-id sg-app \
  --ip-permissions '[
    {"IpProtocol":"tcp","FromPort":8080,"ToPort":8080,"UserIdGroupPairs":[{"GroupId":"sg-web","Description":"App port from web tier"}]},
    {"IpProtocol":"tcp","FromPort":8443,"ToPort":8443,"UserIdGroupPairs":[{"GroupId":"sg-web","Description":"App TLS from web tier"}]}
  ]'

# Add outbound rule (default allows all - restrict for security)
aws ec2 authorize-security-group-egress --group-id sg-db \
  --ip-permissions '[
    {"IpProtocol":"tcp","FromPort":443,"ToPort":443,"IpRanges":[{"CidrIp":"0.0.0.0/0","Description":"HTTPS outbound for patches"}]}
  ]'

# Remove default allow-all outbound rule
aws ec2 revoke-security-group-egress --group-id sg-db \
  --ip-permissions '[{"IpProtocol":"-1","IpRanges":[{"CidrIp":"0.0.0.0/0"}]}]'

# Describe security group rules
aws ec2 describe-security-group-rules \
  --filters Name=group-id,Values=sg-xxx \
  --query 'SecurityGroupRules[*].{Direction:IsEgress,Protocol:IpProtocol,FromPort:FromPort,ToPort:ToPort,Source:CidrIpv4||ReferencedGroupInfo.GroupId,Description:Description}' \
  --output table

# List all security groups in VPC
aws ec2 describe-security-groups --filters Name=vpc-id,Values=vpc-xxx \
  --query 'SecurityGroups[*].{Name:GroupName,ID:GroupId,Description:Description,InRules:length(IpPermissions),OutRules:length(IpPermissionsEgress)}' \
  --output table

# Find security groups with overly permissive rules (0.0.0.0/0 inbound)
aws ec2 describe-security-groups --filters Name=vpc-id,Values=vpc-xxx \
  --query 'SecurityGroups[?IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]].{Name:GroupName,ID:GroupId}' \
  --output table

# Delete security group
aws ec2 delete-security-group --group-id sg-xxx
```

### Managed Prefix Lists

```bash
# Create prefix list for on-premises CIDRs
aws ec2 create-managed-prefix-list \
  --prefix-list-name "on-premises-cidrs" \
  --max-entries 20 \
  --address-family IPv4 \
  --entries '[
    {"Cidr":"10.100.0.0/16","Description":"VMware management"},
    {"Cidr":"10.101.0.0/16","Description":"VMware production"},
    {"Cidr":"10.102.0.0/16","Description":"VMware development"}
  ]'

# Use prefix list in security group rule
aws ec2 authorize-security-group-ingress --group-id sg-xxx \
  --ip-permissions '[{"IpProtocol":"tcp","FromPort":22,"ToPort":22,"PrefixListIds":[{"PrefixListId":"pl-xxx","Description":"SSH from on-premises"}]}]'

# Describe prefix list
aws ec2 describe-managed-prefix-lists --prefix-list-ids pl-xxx
aws ec2 get-managed-prefix-list-entries --prefix-list-id pl-xxx
```

---

## Network ACL CLI Commands

```bash
# Create Network ACL
aws ec2 create-network-acl --vpc-id vpc-xxx \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=private-nacl}]'

# Add inbound rule (rule number determines priority - lower = higher priority)
aws ec2 create-network-acl-entry \
  --network-acl-id acl-xxx \
  --rule-number 100 \
  --protocol tcp \
  --port-range From=443,To=443 \
  --cidr-block 0.0.0.0/0 \
  --rule-action allow \
  --ingress

# Add outbound rule
aws ec2 create-network-acl-entry \
  --network-acl-id acl-xxx \
  --rule-number 100 \
  --protocol tcp \
  --port-range From=1024,To=65535 \
  --cidr-block 0.0.0.0/0 \
  --rule-action allow \
  --egress

# Associate NACL with subnet
aws ec2 replace-network-acl-association \
  --association-id aclassoc-xxx \
  --network-acl-id acl-xxx

# Describe NACL entries
aws ec2 describe-network-acls --network-acl-ids acl-xxx \
  --query 'NetworkAcls[0].Entries[*].{Rule:RuleNumber,Egress:Egress,Protocol:Protocol,Ports:PortRange,CIDR:CidrBlock,Action:RuleAction}' \
  --output table

# Delete NACL entry
aws ec2 delete-network-acl-entry --network-acl-id acl-xxx --rule-number 100 --ingress
```

---

## Transit Gateway CLI Commands

### Transit Gateway Lifecycle

```bash
# Create Transit Gateway
aws ec2 create-transit-gateway \
  --description "Migration Hub TGW" \
  --options '{
    "AmazonSideAsn": 64512,
    "AutoAcceptSharedAttachments": "enable",
    "DefaultRouteTableAssociation": "disable",
    "DefaultRouteTablePropagation": "disable",
    "VpnEcmpSupport": "enable",
    "DnsSupport": "enable",
    "TransitGatewayCidrBlocks": ["10.99.0.0/24"]
  }' \
  --tag-specifications 'ResourceType=transit-gateway,Tags=[{Key=Name,Value=migration-tgw}]'

# Describe Transit Gateway
aws ec2 describe-transit-gateways --transit-gateway-ids tgw-xxx \
  --query 'TransitGateways[0].{ID:TransitGatewayId,State:State,ASN:Options.AmazonSideAsn,CIDR:Options.TransitGatewayCidrBlocks}'

# Delete Transit Gateway (must remove all attachments first)
aws ec2 delete-transit-gateway --transit-gateway-id tgw-xxx
```

### TGW VPC Attachments

```bash
# Create VPC attachment
aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id tgw-xxx \
  --vpc-id vpc-xxx \
  --subnet-ids subnet-tgw-1a subnet-tgw-1b subnet-tgw-1c \
  --options '{"DnsSupport":"enable","ApplianceModeSupport":"disable"}' \
  --tag-specifications 'ResourceType=transit-gateway-attachment,Tags=[{Key=Name,Value=production-vpc-attachment}]'

# Enable appliance mode (for inspection VPC with firewall appliance)
aws ec2 modify-transit-gateway-vpc-attachment \
  --transit-gateway-attachment-id tgw-attach-xxx \
  --options '{"ApplianceModeSupport":"enable"}'

# List all VPC attachments
aws ec2 describe-transit-gateway-vpc-attachments \
  --filters Name=transit-gateway-id,Values=tgw-xxx \
  --query 'TransitGatewayVpcAttachments[*].{ID:TransitGatewayAttachmentId,VPC:VpcId,State:State,Subnets:SubnetIds}' \
  --output table

# Delete VPC attachment
aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id tgw-attach-xxx
```

### TGW Route Tables

```bash
# Create TGW route table
aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id tgw-xxx \
  --tag-specifications 'ResourceType=transit-gateway-route-table,Tags=[{Key=Name,Value=production-rt}]'

# Associate attachment with route table
aws ec2 associate-transit-gateway-route-table \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --transit-gateway-attachment-id tgw-attach-xxx

# Enable route propagation
aws ec2 enable-transit-gateway-route-table-propagation \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --transit-gateway-attachment-id tgw-attach-xxx

# Add static route
aws ec2 create-transit-gateway-route \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --destination-cidr-block 0.0.0.0/0 \
  --transit-gateway-attachment-id tgw-attach-inspection-xxx

# Search routes in TGW route table
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --filters Name=type,Values=static,propagated \
  --query 'Routes[*].{CIDR:DestinationCidrBlock,Type:Type,AttachmentID:TransitGatewayAttachments[0].TransitGatewayAttachmentId,State:State}' \
  --output table

# Delete static route
aws ec2 delete-transit-gateway-route \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --destination-cidr-block 0.0.0.0/0

# Disable propagation
aws ec2 disable-transit-gateway-route-table-propagation \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --transit-gateway-attachment-id tgw-attach-xxx
```

### TGW Peering (Cross-Region)

```bash
# Create peering attachment
aws ec2 create-transit-gateway-peering-attachment \
  --transit-gateway-id tgw-xxx \
  --peer-transit-gateway-id tgw-peer-xxx \
  --peer-region us-west-2 \
  --peer-account-id 123456789012 \
  --tag-specifications 'ResourceType=transit-gateway-attachment,Tags=[{Key=Name,Value=east-west-peering}]'

# Accept peering (run in peer region)
aws ec2 accept-transit-gateway-peering-attachment \
  --transit-gateway-attachment-id tgw-attach-peer-xxx \
  --region us-west-2

# Add route via peering
aws ec2 create-transit-gateway-route \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --destination-cidr-block 10.10.0.0/16 \
  --transit-gateway-attachment-id tgw-attach-peer-xxx
```

---

## VMware-to-AWS Network Mapping Table

| VMware Construct | AWS Equivalent | CLI to Create | Key Consideration |
|---|---|---|---|
| vCenter Datacenter | AWS Region | N/A (selection) | Choose region closest to users |
| Cluster | Availability Zone | N/A (selection) | Use 3 AZs minimum |
| dvSwitch | VPC | `create-vpc` | One VPC per dvSwitch or logical boundary |
| Standard vSwitch | VPC (simpler) | `create-vpc` | May consolidate multiple vSS into one VPC |
| VLAN | Subnet | `create-subnet` | Each VLAN becomes a /24 or appropriately sized subnet |
| Port Group | Subnet + Security Group | `create-subnet` + `create-security-group` | Port group maps to both constructs |
| NSX DFW Rule | Security Group Rule | `authorize-security-group-ingress` | Stateful - no return rule needed |
| ESG Firewall Rule | Network ACL | `create-network-acl-entry` | Stateless - must allow return traffic |
| ESG NAT | NAT Gateway | `create-nat-gateway` | Managed service, no instance to maintain |
| ESG Router | Route Table | `create-route-table` + `create-route` | Implicit VPC router handles routing |
| NSX Logical Router T0 | Transit Gateway | `create-transit-gateway` | Inter-VPC and external routing |
| NSX Logical Router T1 | VPC Router (implicit) | N/A (automatic) | Each VPC has an implicit router |
| ESG Load Balancer | ALB/NLB | `elbv2 create-load-balancer` | Choose ALB (HTTP) or NLB (TCP/UDP) |
| NSX VPN | Site-to-Site VPN | `create-vpn-connection` | IPSec VPN with BGP or static routing |
| Physical Firewall | AWS Network Firewall | `network-firewall create-firewall` | Managed IDS/IPS service |

---

## CIDR Planning Guidelines

### IP Address Space Allocation

```
RFC 1918 Private Ranges:
  10.0.0.0/8      - 16,777,216 IPs (Class A)
  172.16.0.0/12   - 1,048,576 IPs  (Class B range)
  192.168.0.0/16  - 65,536 IPs     (Class C)

AWS VPC CIDR Constraints:
  Minimum: /28 (16 IPs)
  Maximum: /16 (65,536 IPs)
  Secondary CIDRs: Up to 4 additional blocks per VPC
```

### AWS Reserved IPs Per Subnet (5 IPs)

For a subnet 10.1.1.0/24:
```
10.1.1.0   - Network address
10.1.1.1   - VPC router
10.1.1.2   - DNS server
10.1.1.3   - Reserved for future use
10.1.1.255 - Broadcast (not supported, but reserved)
```

### CIDR Calculation Quick Reference

| CIDR | Total IPs | Usable (AWS) | Typical Use |
|---|---|---|---|
| /16 | 65,536 | N/A (VPC level) | VPC CIDR |
| /20 | 4,096 | 4,091 | Large workload subnet (EKS, containers) |
| /22 | 1,024 | 1,019 | Medium workload subnet |
| /24 | 256 | 251 | Standard workload subnet |
| /26 | 64 | 59 | Small subnet (load balancers, endpoints) |
| /27 | 32 | 27 | Small subnet (limited instances) |
| /28 | 16 | 11 | Minimum subnet (TGW, firewall endpoints) |

### Non-Overlapping CIDR Verification

```bash
# List all VPC CIDRs in an account (all regions)
for region in $(aws ec2 describe-regions --query 'Regions[*].RegionName' --output text); do
  echo "--- $region ---"
  aws ec2 describe-vpcs --region $region \
    --query 'Vpcs[*].{VPC:VpcId,CIDR:CidrBlock,Name:Tags[?Key==`Name`].Value|[0]}' \
    --output table 2>/dev/null
done

# Check if a CIDR overlaps with existing VPCs
# (Manual check - compare proposed CIDR against all existing)
aws ec2 describe-vpcs --query 'Vpcs[*].CidrBlockAssociationSet[*].CidrBlock' --output text
```

---

## Security Group Best Practices

### Rule Design Principles

1. **Least privilege**: Only allow the minimum ports and sources needed.
2. **Use SG references over CIDRs**: Referencing another SG is more resilient to IP changes.
3. **Descriptive rules**: Every rule should have a Description field explaining its purpose.
4. **Tag thoroughly**: Name, Environment, Application, Tier, MigratedFrom.
5. **No 0.0.0.0/0 inbound** except for public-facing services behind load balancers.
6. **Restrict outbound**: Default outbound allows all. Restrict to required destinations.
7. **Separate management access**: Use a dedicated SG for SSH/RDP. Allow only from bastion or SSM.

### Common Migration Mistakes

| Mistake | Impact | Fix |
|---|---|---|
| Copy all VMware rules as CIDR-based | Breaks when IPs change | Use SG references for intra-VPC |
| Allow 0.0.0.0/0 on SSH/RDP | Security vulnerability | Restrict to bastion SG or SSM |
| Forget UDP rules | DNS, NTP, syslog fail | Add UDP 53 (DNS), UDP 123 (NTP) |
| Forget ICMP rules | Health checks, ping fail | Add ICMP from monitoring sources |
| No outbound restrictions | Exfiltration risk | Allow only needed outbound ports |
| Too many SGs per ENI | Hits 5 SG limit | Consolidate related rules |

---

## Network Validation Commands

### VPC Reachability Analyzer

```bash
# Create a network insights path
aws ec2 create-network-insights-path \
  --source eni-xxx \
  --destination eni-yyy \
  --protocol TCP \
  --destination-port 3306 \
  --tag-specifications 'ResourceType=network-insights-path,Tags=[{Key=Name,Value=app-to-db}]'

# Start analysis
aws ec2 start-network-insights-analysis \
  --network-insights-path-id nip-xxx

# Get results
aws ec2 describe-network-insights-analyses \
  --network-insights-analysis-ids nia-xxx \
  --query 'NetworkInsightsAnalyses[0].{
    Reachable: NetworkPathFound,
    Status: Status,
    ForwardPath: ForwardPathComponents[*].{Component:Component.Id,ACL:AclRule,SG:SecurityGroupRule,RT:RouteTableRoute},
    Explanations: Explanations[*].{Direction:Direction,Detail:ExplanationCode,Component:Component.Id}
  }'

# List all paths
aws ec2 describe-network-insights-paths \
  --query 'NetworkInsightsPaths[*].{ID:NetworkInsightsPathId,Source:Source,Dest:Destination,Port:DestinationPort,Protocol:Protocol}' \
  --output table
```

### VPC Flow Logs

```bash
# Create Flow Log to CloudWatch Logs
aws ec2 create-flow-log \
  --resource-type VPC \
  --resource-ids vpc-xxx \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flow-logs/vpc-xxx \
  --deliver-logs-permission-arn arn:aws:iam::123456789012:role/VPCFlowLogsRole \
  --max-aggregation-interval 60 \
  --tag-specifications 'ResourceType=vpc-flow-log,Tags=[{Key=Name,Value=prod-vpc-flows}]'

# Create Flow Log to S3
aws ec2 create-flow-log \
  --resource-type VPC \
  --resource-ids vpc-xxx \
  --traffic-type ALL \
  --log-destination-type s3 \
  --log-destination arn:aws:s3:::my-flow-logs-bucket/vpc-xxx/ \
  --max-aggregation-interval 60

# Describe Flow Logs
aws ec2 describe-flow-logs \
  --filter Name=resource-id,Values=vpc-xxx \
  --query 'FlowLogs[*].{ID:FlowLogId,Status:FlowLogStatus,Traffic:TrafficType,Destination:LogDestinationType}' \
  --output table

# Query Flow Logs in CloudWatch (find rejected traffic)
aws logs filter-log-events \
  --log-group-name /aws/vpc/flow-logs/vpc-xxx \
  --filter-pattern "REJECT" \
  --start-time $(date -d '1 hour ago' +%s000) \
  --query 'events[*].message' \
  --output text

# Delete Flow Log
aws ec2 delete-flow-logs --flow-log-ids fl-xxx
```

### VPN Monitoring

```bash
# Check VPN tunnel status
aws ec2 describe-vpn-connections \
  --vpn-connection-ids vpn-xxx \
  --query 'VpnConnections[0].VgwTelemetry[*].{
    Tunnel: OutsideIpAddress,
    Status: Status,
    StatusMessage: StatusMessage,
    AcceptedRoutes: AcceptedRouteCount,
    LastStatusChange: LastStatusChange
  }' \
  --output table

# Check BGP routes received
aws ec2 describe-vpn-connections \
  --vpn-connection-ids vpn-xxx \
  --query 'VpnConnections[0].Routes[*].{CIDR:DestinationCidrBlock,Source:Source,State:State}' \
  --output table

# CloudWatch metrics for VPN
aws cloudwatch get-metric-statistics \
  --namespace AWS/VPN \
  --metric-name TunnelState \
  --dimensions Name=VpnId,Value=vpn-xxx \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average
```

### DNS Validation

```bash
# List Route 53 hosted zones
aws route53 list-hosted-zones \
  --query 'HostedZones[*].{ID:Id,Name:Name,Private:Config.PrivateZone,Records:ResourceRecordSetCount}' \
  --output table

# List records in a hosted zone
aws route53 list-resource-record-sets --hosted-zone-id Z1234567890 \
  --query 'ResourceRecordSets[*].{Name:Name,Type:Type,TTL:TTL,Values:ResourceRecords[*].Value}' \
  --output table

# Check resolver endpoints
aws route53resolver list-resolver-endpoints \
  --query 'ResolverEndpoints[*].{Name:Name,ID:Id,Direction:Direction,Status:Status,IPs:IpAddressCount}' \
  --output table

# Check resolver rules
aws route53resolver list-resolver-rules \
  --query 'ResolverRules[*].{Name:Name,Domain:DomainName,Type:RuleType,Status:Status}' \
  --output table

# Test DNS resolution from within an instance
# nslookup app.internal.example.com
# dig +short app.internal.example.com
# host app.internal.example.com
```

### Connectivity Testing from EC2 Instances

```bash
# Install testing tools (Amazon Linux 2)
sudo yum install -y nc traceroute bind-utils

# TCP connectivity test
nc -zv <target-ip> <port> -w 5

# HTTP/HTTPS test
curl -Iv --connect-timeout 5 https://<target>

# DNS resolution
nslookup <hostname>
dig <hostname> +short

# Traceroute
traceroute -T -p <port> <target-ip>

# MTU test (check for packet fragmentation issues)
ping -M do -s 1472 <target-ip>

# Check local routing table
ip route show

# Check security group metadata from instance
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -sH "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/network/interfaces/macs/
```
