# IT Operations & Support Lab

**Windows Server | Active Directory | ServiceNow | IT Support | Troubleshooting**

## About This Project

I built this lab to practise the kind of tasks that are commonly handled in an IT Support or Service Desk role.

I wanted to understand how a company manages its users, computers, accounts and everyday IT issues. Instead of only learning the theory, I set up a virtual lab and worked through these tasks myself.

The lab runs on my Ubuntu laptop using VMware Workstation. I installed Windows Server, configured a domain, created user accounts and groups, and practised investigating login failures and account lockouts.

I also used ServiceNow to create and update incident records, add work notes and understand how IT support teams keep track of reported problems.

This repository is where I document the work, the steps I followed, the issues I came across and the screenshots that show the results.

## What I Have Worked On

### 1. Windows Server and Active Directory

- Installed and configured Windows Server 2022 in VMware Workstation.
- Set up a domain controller named `DC01`.
- Created the domain `ITLAB.LOCAL`.
- Installed Active Directory Domain Services (AD DS) and DNS.
- Created organisational units to keep users and groups organised.
- Created user accounts and security groups.
- Added users to the appropriate groups and checked their membership.
- Worked with basic account management, including enabling accounts, unlocking accounts and resetting passwords.

### 2. User Login and Account Lockout Investigation

I also practised investigating a user account that was getting locked after failed login attempts.

During this exercise, I:

- Reviewed Windows Security logs on the domain controller.
- Checked Event ID **4625** for failed login attempts.
- Checked Event ID **4740** for an account lockout.
- Reviewed the account name, logon type, failure status and other available event details.
- Unlocked the affected account and reset its password.
- Checked the account status after recovery.

This exercise helped me understand where to look when a user reports that they cannot log in or that their account has been locked.

The activity was carried out in my own lab environment.

### 3. ServiceNow and Incident Management

I used a ServiceNow Personal Developer Instance to practise working with IT support tickets.

The work included:

- Creating incident records for reported issues.
- Selecting incident categories and setting impact and urgency.
- Reviewing incident priority and assignment groups.
- Adding work notes to record troubleshooting activities.
- Checking incident status and resolution information.
- Reviewing the SLA information displayed on an incident.

I am using these exercises to understand how support teams record issues, track their progress and keep a history of the work performed.

**Note:** The incidents documented here are shown according to their actual status. I have not marked an issue as resolved where the fix has not been verified.

### 4. Ubuntu and VMware Troubleshooting

I also worked through a VMware issue on my Ubuntu host where the virtual machines could not start because the required VMware kernel modules were not loaded.

I investigated the issue, checked the system configuration and installed the required modules.

I then verified that the `vmmon` and `vmnet` modules were loaded and confirmed that the virtual machine could start again.

This gave me additional practice with Linux commands, system services and virtualisation troubleshooting.

## Lab Setup

| Component | Details |
|---|---|
| Host operating system | Ubuntu Linux |
| Virtualisation software | VMware Workstation 25.0.1 |
| Server operating system | Windows Server 2022 |
| Server name | DC01 |
| Domain name | ITLAB.LOCAL |
| Domain controller IP | 172.16.241.10 |
| Virtual network | VMware Host-only VMnet1 |
| ITSM platform | ServiceNow Personal Developer Instance |

## Tools and Technologies

- **Operating Systems:** Ubuntu Linux, Windows Server 2022
- **Directory Services:** Active Directory Domain Services
- **Networking:** DNS, TCP/IP, VMware Host-only Networking
- **Virtualisation:** VMware Workstation
- **IT Service Management:** ServiceNow
- **Troubleshooting:** Windows Event Viewer, PowerShell, Linux terminal

## What I Learned

Working on this lab has helped me understand several tasks that are important in day-to-day IT support:

- How a Windows domain and domain controller work.
- How user accounts and security groups are managed in Active Directory.
- Why DNS is important in a Windows domain.
- How to investigate failed login attempts using Windows Security logs.
- How account lockouts are identified and handled.
- How incidents are recorded, updated and tracked in ServiceNow.
- How to troubleshoot basic Linux and VMware issues.

I have also learned that resolving a technical issue is only part of the job. Recording what happened, documenting the checks performed and keeping the incident status accurate are equally important.

## Repository Contents

I will use this repository to maintain:

- Lab setup and configuration notes.
- Active Directory procedures.
- Troubleshooting steps and investigation reports.
- Screenshots of important configurations and results.
- ServiceNow incident examples.
- Lessons learned from each exercise.

## Project Status

**In progress.**

The core Windows Server and Active Directory setup is complete. I have also completed practical exercises involving user account management, account lockout investigation and basic ServiceNow incident handling.

I am continuing to organise the documentation and evidence as I develop the lab further.
