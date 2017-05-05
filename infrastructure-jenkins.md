# OMPI Jenkins Setup

The Open MPI community runs a Jenkins build server (and fleet of build workers) to check both pull requests and new commits.  The server runs on [[aws.open-mpi.org|infrastructure/AWS]], with builders running at a number of institutions as well as AWS.  In addition, Mellanox and IBM run their own Jenkins master, as there is some significant level of trust between master and slave.  This page does not document how to use Jenkins, but instead is notes on how Jenkins is currently configured.  Brian and Howard have been doing most of the configuration lately.

## EC2 Builders

EC2 Builders run in the Open MPI Production account (same place `aws.open-mpi.org` runs), using the Jenkins EC2 plugin, which does auto scaling and instance stop/terminate when idle.  The configuration is pretty straight forward, configured in the master configuration screen on Jenkins.  `aws.open-mpi.org` has a role that allows all the permissions needed to modify EC2 instance state, meaning that we don't embed AWS creds in Jenkins, but instead use the `Use EC2 instance profile to obtain credentials` option.

There are a number of disadvantages to starting/stoping an instance (roughly equivalent to turning off the machine, then turning it back on later), so we terminate instances when idle.  This means we also build a new instance every time we need new workers.  Initially, we did this by having a long CloudInit script that installed all the packages, but this slowed new instance startup time and sometimes made Jenkins angry.  So we now custom-build AMIs for all our test platforms and skip the CloudInit script.

### Current AMIs

| AMI          | Description        | Parent AMI   | Default User |
|--------------|--------------------|--------------|--------------|
| ami-d0c75eb0 | Amazon Linux 17.03 | ami-8ca83fec | ec2-user     |
| ami-aef960ce | FreeBSD 11         | ami-6926f809 | ec2-user     |
| ami-0e9b086e | RHEL 7.3           | ami-6f68cf0f | ec2-user     |
| ami-569c0f36 | SLES 12            | ami-e4a30084 | ec2-user     |
| ami-68950608 | Ubuntu 16.04       | ami-a58d0dc5 | ubuntu       |

### Building a New AMI

Follow the instructions in https://github.com/open-mpi/ompi-scripts/blob/master/jenkins/customize-ami.sh to build a new Jenkins builder AMI (The script works for all the OSes listed above; some updates may be needed for new OSes / releases).  You must be using the ompi-aws-production (518752846868) account when building new AMIs; if you don't have access talk to Brian, Jeff, or Howard.  Add the AMI id to the table above when the AMI is completed.

### Adding a New AMI to the Build Fleet

Configure Jenkins as below.  Launch a test builder to verify that it becomes health.  The RHEL ami billing code doesn't support spot pricing, so we use a t2.medium instead of a spot m4.large for building.  The t2 can run into credit exhaustion problems, but is significantly cheaper than the m4 on-demand pricing.

Configuration (all AMIs except RHEL):

    Instance Type: M4Large
    Availability Zone: us-west-2c
    Use Spot Instances: <yes>
    Spot Max Bid Price: <approximately 2x on-demand price>
    Security group names: sg-f87d7a9e
    Remote FS root: /home/<DEFAULT_USER>
    Remote user: DEFAULT_USER
    AMI Type: unix
    Root command prefix: sudo
    Remote ssh port: 22
    Labels: <LABELS FROM customize-ami.sh>
    Idle termination time: -5
    User Date:
    TBD
    Number of Executors: 1
    Stop/Disconnect on Idle Timeout: True
    Subnet ID for VPC: subnet-a9e154f1
    Instance Cap: 5
    IAM Instance Profile: arn:aws:iam::518752846868:instance-profile/jenkins-worker
    Associate Public IP: True

Configuration (RHEL):

    Instance Type: T2Micro
    Availability Zone: us-west-2c
    Security group names: sg-f87d7a9e
    Remote FS root: /home/<DEFAULT_USER>
    Remote user: DEFAULT_USER
    AMI Type: unix
    Root command prefix: sudo
    Remote ssh port: 22
    Labels: <LABELS FROM customize-ami.sh>
    Idle termination time: -5
    User Date:
    TBD
    Number of Executors: 1
    Stop/Disconnect on Idle Timeout: True
    Subnet ID for VPC: subnet-a9e154f1
    Instance Cap: 5
    IAM Instance Profile: arn:aws:iam::518752846868:instance-profile/jenkins-worker
    Associate Public IP: True

The `Idle termination time: -5` is not a typo.  EC2 bills in hour increments.  So if an instance gets stopped after running 30 minutes or after 59 minutes, it's the same cost.  -5 means Jenkins won't stop an instance until 5 minutes before the hour is up, maximizing instance reuse if there are multiple builds in the hour.
