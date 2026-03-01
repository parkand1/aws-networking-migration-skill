# aws-networking-migration-skill

Skill package for VMware-to-AWS network migration: VPC design, Transit Gateway, security group mapping, subnet planning, and network conversion validation.

## Package URL

```
git@github.com:parkand1/aws-networking-migration-skill.git
```

## Skill Path

```
skills/aws-networking-migration
```

## Contents

```
skills/aws-networking-migration/
  SKILL.md                          - Core skill: VMware network analysis, VPC design patterns,
                                      Transit Gateway, security groups, route tables, DNS cutover,
                                      hybrid connectivity, IaC review, validation, troubleshooting
  references/
    operations.md                   - Complete CLI reference for VPC, subnets, security groups,
                                      NACLs, Transit Gateway, prefix lists, flow logs, reachability
                                      analyzer, VPN monitoring, and DNS validation
    official-links.md               - Curated links to VPC, Transit Gateway, Direct Connect, VPN,
                                      Route 53, Flow Logs, Reachability Analyzer, Network Firewall,
                                      IaC modules, and AWS architecture guidance
  agents/
    openai.yaml                     - OpenAI agent interface definition
```

## Topics Covered

- VMware network topology analysis (VLANs, port groups, dvSwitches, standard vSwitches)
- VMware-to-AWS construct mapping (VLAN to subnet, port group to security group, dvSwitch to VPC)
- VPC design patterns (single VPC, multi-VPC peering, hub-and-spoke with Transit Gateway)
- Transit Gateway configuration and route table design
- Subnet planning and CIDR allocation strategies
- Security group design from VMware port group and NSX firewall rules
- Network ACL configuration
- Route table design (public, private, database, Transit Gateway)
- IaC template review workflow (Terraform, CloudFormation, CDK)
- DNS cutover planning with Route 53 and hybrid resolver
- VPN and Direct Connect for hybrid connectivity during migration
- Network validation and testing (Reachability Analyzer, Flow Logs)
- Troubleshooting connectivity failures, routing issues, and security group conflicts
