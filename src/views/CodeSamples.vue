<template>
  <div class="max-w-4xl mx-auto px-6 py-16 animate-fade-up">
    <h1 class="text-4xl font-extrabold text-white text-center mb-3">Programs</h1>
    <p class="text-slate-400 text-center mb-10">
      Here are a few live demo apps I created, and code samples I have developed.
      Feel free to copy and use them.
    </p>

    <div class="space-y-4">
      <!-- ============ OHGO Camera App ============ -->
      <section class="sample" :class="{ 'border-brand/50': isOpen(0), 'acc-open-parent': isOpen(0) }">
        <button class="acc-btn" :aria-expanded="isOpen(0)" @click="toggle(0)">
          <span class="text-slate-100">OHGO API App: View cameras throughout Ohio</span>
          <span class="toggle">{{ isOpen(0) ? '−' : '+' }}</span>
        </button>
        <div class="acc-panel" :class="{ 'acc-open': isOpen(0) }">
          <div class="acc-inner">
            <div class="px-6 pb-6">
          <p class="text-slate-400 text-sm mb-4">
            Hit the "Show Random Camera" button for a random Ohio camera that updates
            every second, or pick a specific camera from the dropdown.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-3 mb-4">
            <button
              class="px-5 py-2.5 rounded-xl bg-brand text-white font-semibold shadow-lg shadow-brand/40 hover:bg-brand-dark transition-colors"
              @click="selectRandomCamera"
            >Show Random Camera</button>
            <select
              v-model.number="cameraIndex"
              class="w-full sm:w-auto max-w-full rounded-xl bg-surface border border-white/15 px-4 py-2.5 text-white focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/30 transition"
              @change="applySelectedCamera"
            >
              <option :value="null" disabled>— Pick a camera —</option>
              <option v-for="(cam, i) in cameras" :key="i" :value="i">{{ cam.mainRoute }}</option>
            </select>
          </div>
          <div v-if="selectedCamera" class="text-center">
            <p class="text-brand-light font-semibold mb-3">Street View name: {{ selectedCamera.mainRoute }}</p>
            <img
              :src="selectedCamera.largeUrl"
              alt="Ohio traffic camera image"
              class="mx-auto max-w-full rounded-xl border border-white/10"
              @error="handleImageError"
            />
          </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ============ GitHub API App ============ -->
      <section class="sample" :class="{ 'border-brand/50': isOpen(1), 'acc-open-parent': isOpen(1) }">
        <button class="acc-btn" :aria-expanded="isOpen(1)" @click="toggle(1)">
          <span class="text-slate-100">JavaScript: Github API app</span>
          <span class="toggle">{{ isOpen(1) ? '−' : '+' }}</span>
        </button>
        <div class="acc-panel" :class="{ 'acc-open': isOpen(1) }">
          <div class="acc-inner">
            <div class="px-6 pb-6">
          <p class="text-slate-400 text-sm mb-4">
            Type a Github username below and hit enter to see their profile.
          </p>
          <form class="flex gap-2 max-w-md mx-auto mb-6" @submit.prevent="getProfile">
            <input
              v-model="username"
              type="text"
              placeholder="Username (e.g. testing42)"
              class="flex-grow rounded-xl bg-surface border border-white/15 px-4 py-2.5 text-white placeholder-slate-500 focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/30 transition"
            />
            <button
              type="submit"
              class="px-5 py-2.5 rounded-xl bg-brand text-white font-semibold hover:bg-brand-dark transition-colors"
            >Submit</button>
          </form>

          <p v-if="ghError" class="text-center text-red-400 text-sm">{{ ghError }}</p>

          <div v-if="user" class="max-w-md mx-auto bg-surface-card border border-white/10 rounded-2xl overflow-hidden">
            <div class="bg-brand/20 border-b border-white/10 px-4 py-3 text-center">
              <h3 class="font-bold text-white">{{ user.name || user.login }}</h3>
            </div>
            <div class="p-5 text-center">
              <img :src="user.avatar_url" alt="Avatar" class="mx-auto rounded-full w-32 h-32 mb-4 border-2 border-brand/50" />
              <div class="flex justify-center gap-4 text-sm text-slate-300 mb-4">
                <span><strong class="text-brand-light">{{ user.public_repos }}</strong> repos</span>
                <span><strong class="text-brand-light">{{ user.public_gists }}</strong> gists</span>
                <span>Member since <strong class="text-brand-light">{{ memberSince }}</strong></span>
              </div>
              <p v-if="user.blog" class="text-sm text-slate-400 break-all mb-1">Website: {{ user.blog }}</p>
              <p v-if="user.email" class="text-sm text-slate-400 mb-4">Email: {{ user.email }}</p>
              <a
                :href="user.html_url"
                target="_blank"
                rel="noopener"
                class="inline-block px-5 py-2 rounded-xl border border-white/15 text-sm font-semibold text-slate-200 hover:border-brand hover:text-brand-light transition-colors"
              >Visit Github</a>
            </div>
          </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ============ 3D Star ============ -->
      <section class="sample" :class="{ 'border-brand/50': isOpen(2), 'acc-open-parent': isOpen(2) }">
        <button class="acc-btn" :aria-expanded="isOpen(2)" @click="toggle(2)">
          <span class="text-slate-100">3D interactable rotating Mario star</span>
          <span class="toggle">{{ isOpen(2) ? '−' : '+' }}</span>
        </button>
        <div class="acc-panel" :class="{ 'acc-open': isOpen(2) }">
          <div class="acc-inner">
            <div
              class="relative"
              :style="{ backgroundImage: `url(${starBackground})`, backgroundSize: 'cover', backgroundPosition: 'center' }"
            >
              <p class="text-brand-light text-sm text-center py-3 bg-black/60">
                This is a 3D rotating star that you can drag to rotate and zoom with your mouse or scroll wheel.
              </p>
              <div ref="starContainer" class="w-full h-[60vh]"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- ============ AI Image Slider ============ -->
      <section class="sample" :class="{ 'border-brand/50': isOpen(3), 'acc-open-parent': isOpen(3) }">
        <button class="acc-btn" :aria-expanded="isOpen(3)" @click="toggle(3)">
          <span class="text-slate-100">Flux AI Comfyui Image slider</span>
          <span class="toggle">{{ isOpen(3) ? '−' : '+' }}</span>
        </button>
        <div class="acc-panel" :class="{ 'acc-open': isOpen(3) }">
          <div class="acc-inner">
            <div class="px-6 pb-6">
          <p class="text-slate-400 text-sm mb-4">
            A custom slideshow I created with 3 locally generated AI images.
          </p>
          <div class="relative rounded-2xl overflow-hidden border border-white/10 aspect-video bg-black">
            <div
              v-for="(slide, i) in aiSlides"
              :key="i"
              class="absolute inset-0 transition-opacity duration-[1500ms]"
              :class="i === currentSlide ? 'opacity-100' : 'opacity-0'"
            >
              <img :src="slide.src" :alt="slide.caption" class="w-full h-full object-contain" />
              <div class="absolute bottom-0 inset-x-0 bg-black/60 text-white text-xs text-center py-2">
                {{ slide.caption }}
              </div>
            </div>
          </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ============ Script samples ============ -->
      <section
        v-for="(sample, i) in tokenizedSamples"
        :key="sample.title"
        class="sample"
        :class="{ 'border-brand/50': isOpen(i + 4), 'acc-open-parent': isOpen(i + 4) }"
      >
        <button class="acc-btn" :aria-expanded="isOpen(i + 4)" @click="toggle(i + 4)">
          <span class="text-slate-100">{{ sample.title }}</span>
          <span class="toggle">{{ isOpen(i + 4) ? '−' : '+' }}</span>
        </button>
        <div class="acc-panel" :class="{ 'acc-open': isOpen(i + 4) }">
          <div class="acc-inner">
            <div class="px-6 pb-6">
              <div class="ide">
                <div class="ide-bar">
                  <div class="flex items-center gap-2 min-w-0">
                    <span class="ide-dot bg-[#ff5f57]"></span>
                    <span class="ide-dot bg-[#febc2e]"></span>
                    <span class="ide-dot bg-[#28c840]"></span>
                    <span class="ml-2 truncate text-xs text-slate-400 font-mono">{{ sample.file }}</span>
                  </div>
                  <button
                    v-if="sample.code"
                    class="shrink-0 text-xs px-3 py-1.5 rounded-lg border border-white/15 text-slate-300 hover:border-brand hover:text-brand-light transition-colors"
                    @click="copy(sample.code, i + 4)"
                  >
                    {{ copiedIndex === i + 4 ? 'Copied!' : 'Copy' }}
                  </button>
                </div>
                <div v-if="sample.code" class="overflow-x-auto">
                  <table class="ide-code">
                    <tbody>
                      <tr v-for="(line, li) in sample.lines" :key="li">
                        <td class="ide-ln">{{ li + 1 }}</td>
                        <td class="ide-src"><span
                          v-for="(token, ti) in line"
                          :key="ti"
                          :class="token.t === 'plain' ? '' : 'tk-' + token.t"
                        >{{ token.s }}</span></td>
                      </tr>
                    </tbody>
                  </table>
                </div>
                <p v-else class="ide-empty">Script coming soon.</p>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import camerasData from '../assets/cameras.json';
import bearImage from '../assets/bearhottub.png';
import landscapeImage from '../assets/prettylandscape.png';
import redheadImage from '../assets/redheadcountry.png';
import starBackground from '../assets/IrF.gif';

const cameras = camerasData.links;

// ------------------------------------------------------------------
// Lightweight tokeniser for the code viewer. Each language is an
// ordered list of token rules; a rule's regex may only use
// NON-capturing groups (?: ...) because the wrapper group is what
// identifies the token. Tokens are rendered as plain Vue text nodes —
// never v-html — so nothing in a code sample can inject markup.
// Supported: powershell, python, terraform, ansible, bash.
// ------------------------------------------------------------------
const LANG_RULES = {
  powershell: [
    { t: 'comment', re: /#[^\n]*/ },
    { t: 'string', re: /"(?:[^"`]|`.)*"|'[^']*'/ },
    { t: 'variable', re: /\$[\w{}:]+|@\w+/ },
    { t: 'param', re: /-[A-Za-z][\w-]*/ },
    { t: 'member', re: /\.[A-Za-z]\w*/ },
    { t: 'cmdlet', re: /\b[A-Z][a-z]+(?:-[A-Za-z]\w+)+\b/ },
    { t: 'keyword', re: /\b(?:Where|ForEach|if|elseif|else|foreach|for|while|do|function|param|begin|process|end|switch|try|catch|finally|in|and|or|not)\b/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  python: [
    { t: 'comment', re: /#[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|'(?:[^'\\]|\\.)*'/ },
    { t: 'keyword', re: /\b(?:def|class|return|if|elif|else|for|while|import|from|as|with|try|except|finally|raise|lambda|pass|break|continue|global|nonlocal|yield|assert|del|async|await|and|or|not|in|is|None|True|False|self)\b/ },
    { t: 'cmdlet', re: /\b(?:print|len|range|str|int|float|list|dict|set|tuple|open|enumerate|zip|sorted|min|max|sum|abs|input|type|isinstance|super)\b/ },
    { t: 'member', re: /\.[A-Za-z_]\w*/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  terraform: [
    { t: 'comment', re: /#[^\n]*|\/\/[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"/ },
    { t: 'variable', re: /\$\{[^}]*\}/ },
    { t: 'keyword', re: /\b(?:resource|data|variable|output|locals|module|provider|terraform|backend|provisioner|dynamic|for_each|count|depends_on|lifecycle|true|false|null)\b/ },
    { t: 'param', re: /\b[A-Za-z_]\w*(?=\s*=)/ },
    { t: 'cmdlet', re: /\b[a-z_]\w*(?=\()/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  ansible: [
    { t: 'comment', re: /#[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|'[^']*'/ },
    { t: 'variable', re: /\{\{[^}]*\}\}/ },
    { t: 'param', re: /^[\s-]*[\w_]+(?=:)/ },
    { t: 'keyword', re: /\b(?:yes|no|true|false|null)\b/ },
    { t: 'cmdlet', re: /\b(?:apt|apt_key|apt_repository|yum|dnf|copy|template|command|shell|script|service|systemd|user|group|file|lineinfile|blockinfile|stat|slurp|setup|ping|debug|assert|fail|cron|mount|get_url|unarchive|uri|wait_for|reboot|include_tasks|import_playbook|import_tasks|include_role)\b/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  bash: [
    { t: 'comment', re: /#[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|'[^']*'/ },
    { t: 'variable', re: /\$\{?\w+\}?|\$[@*#?!]/ },
    { t: 'keyword', re: /\b(?:if|then|else|elif|fi|for|while|until|do|done|case|esac|function|in|export|local|readonly|return|exit|set|unset|source|read|echo|printf|cd|shift)\b/ },
    { t: 'cmdlet', re: /\b(?:sudo|apt|apt-get|yum|dnf|systemctl|journalctl|grep|awk|sed|curl|wget|tar|gzip|find|xargs|mkdir|cp|mv|rm|chmod|chown|ssh|scp|rsync|git|docker|kubectl)\b/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],
};

// One compiled alternation per language, built on first use.
const COMPILED = {};

function compiledFor(lang) {
  if (COMPILED[lang]) return COMPILED[lang];
  const rules = LANG_RULES[lang];
  if (!rules) return null;
  COMPILED[lang] = {
    re: new RegExp(rules.map((r) => `(${r.re.source})`).join('|'), 'g'),
    types: rules.map((r) => r.t),
  };
  return COMPILED[lang];
}

function tokenize(code, lang) {
  const compiled = compiledFor(lang);
  if (!compiled) {
    return code.split('\n').map((line) => [{ t: 'plain', s: line }]);
  }

  return code.split('\n').map((line) => {
    const tokens = [];
    let cursor = 0;
    let match;
    compiled.re.lastIndex = 0;
    while ((match = compiled.re.exec(line)) !== null) {
      if (match.index > cursor) tokens.push({ t: 'plain', s: line.slice(cursor, match.index) });
      const group = compiled.types.findIndex((_, i) => match[i + 1] !== undefined);
      tokens.push({ t: group >= 0 ? compiled.types[group] : 'plain', s: match[0] });
      cursor = match.index + match[0].length;
    }
    if (cursor < line.length) tokens.push({ t: 'plain', s: line.slice(cursor) });
    return tokens;
  });
}

function toLines(sample) {
  return tokenize(sample.code, sample.lang);
}

export default {
  data() {
    return {
      openPanels: {},
      copiedIndex: null,

      // OHGO camera app
      cameras,
      cameraIndex: 0,
      selectedCamera: { ...cameras[0] },
      refreshTimer: null,

      // Github app
      username: '',
      user: null,
      ghError: null,

      // 3D star
      starBackground,
      starStarted: false,

      // AI slideshow
      currentSlide: 0,
      slideTimer: null,
      aiSlides: [
        { src: bearImage, caption: 'Bear creatures in a hottub drinking coffee.' },
        { src: landscapeImage, caption: 'Beautiful Landscape.' },
        { src: redheadImage, caption: 'Red headed woman in a farm.' },
      ],

      samples: [
        {
          title: 'PowerShell: Remotely clear Teams cache for all users',
          file: 'Clear-TeamsCache.ps1',
          lang: 'powershell',
          code: `Write-Host "Make sure the user's Teams has been quit completely"
Write-Host "This will clear the Teams cache for all users on the PC"

$Computer = Read-Host "Please Enter Computer Name: "

Invoke-Command -ComputerName $Computer -ScriptBlock {
    Get-ChildItem "C:\\Users\\*\\AppData\\Roaming\\Microsoft\\Teams\\*" -directory |
        Where name -in ('application cache','blob_storage','databases','GPUcache','IndexedDB','Local Storage','tmp','Temp','Cache') |
        ForEach { Remove-Item $_.FullName -Recurse -Force }
}`,
        },

        // ---- Empty slots: paste each script between the backticks of `code`,
        //      then rename `title` and `file`. `lang` drives the colouring:
        //      powershell | python | terraform | ansible | bash
        {
          title: 'Python: export a certain number of files to a new csv file.',
          file: 'export1CSVLine.py',
          lang: 'python',
          code: `import csv

import os

 

source_file = "changename.csv"

destination_file = "changename.csv"

line_number = 807  # Change this to the line number you want to export

start_directory = "C:\\path\\to\\data\\here"

 

os.chdir(start_directory)

 

with open(source_file, "r") as source, open(destination_file, "w", newline="") as dest:

    reader = csv.reader(source)

    writer = csv.writer(dest)

   

    for index, row in enumerate(reader):

        if index == line_number - 1:

            writer.writerow(row)

            break`,
        },
        {
          title: 'Terraform: creating multiple aws vms in the same subnet that only you can access',
          file: 'windows-multiservercreation.tf',
          lang: 'terraform',
          code: `# Configure the AWS provider
provider "aws" {
    region = "us-east-2" #change this to whichever reason is clos to you
}

# Create a VPC
resource "aws_vpc" "main" {
    cidr_block = "10.0.0.0/16"
    tags = {
        Name        = "my-windows-vpc"
        Environment = "dev"
    }
}

# Create an internet gateway and attach it to the VPC
resource "aws_internet_gateway" "igw" {
    vpc_id = aws_vpc.main.id
}

# Create a route table for the VPC and associate it with the subnet
resource "aws_route_table" "main" {
    vpc_id = aws_vpc.main.id

    route {
        cidr_block = "0.0.0.0/0"
        gateway_id = aws_internet_gateway.igw.id
    }

    tags = {
        Name = "Main Route Table"
    }
}

# Associate the route table with the subnet
resource "aws_route_table_association" "main" {
    subnet_id      = aws_subnet.main.id
    route_table_id = aws_route_table.main.id
}

# Create a subnet within the VPC
resource "aws_subnet" "main" {
    vpc_id            = aws_vpc.main.id
    cidr_block        = "10.0.1.0/24" #put any private range you would want
    availability_zone = "us-east-2a"
    map_public_ip_on_launch = true   # This enables auto-assignment of public IPs

    tags = {
        Name = "Main Subnet"
    }
}

# Create a security group that allows RDP remoting
resource "aws_security_group" "windows_access" {
    name         = "windows_access_sg"
    description  = "Allow RDP remoting access"
    vpc_id       = aws_vpc.main.id

    # Allow RDP access from all sources (0.0.0.0/0 for testing)
    ingress {
        from_port    = 3389
        to_port      = 3389
        protocol     = "tcp"
        cidr_blocks  = ["0.0.0.0/0"]  # Change this to your specific IP later
        description  = "RDP access"
    }
    
    # Allow all traffic between instances in this security group
    ingress {
        from_port    = 0
        to_port      = 0
        protocol     = "-1"
        self         = true
        description  = "Allow all traffic between instances in this security group"
    }

    # Allow all outbound traffic
    egress {
        from_port    = 0
        to_port      = 0
        protocol     = "-1"
        cidr_blocks  = ["0.0.0.0/0"]
        description  = "Allow all outbound traffic"
    }

    tags = {
        Name = "Windows Server Access Security Group"
    }
}

# Define the servers
locals {
    servers = {
        server1 = "server1"
        server2 = "server2"
    }
}

# Create the Windows Server instances
resource "aws_instance" "windows_server" {  
    for_each       = local.servers
    ami            = "ami-004f67fe399a22169"  # Windows Server 2019 AMI in us-east-2
    instance_type  = "t3.micro"               
    key_name       = "your keyname"         # Replace with your actual key pair name
    vpc_security_group_ids = [aws_security_group.windows_access.id]
    subnet_id      = aws_subnet.main.id
    associate_public_ip_address = true        # Explicitly associate public IP addresses

    tags = {
        Name = each.value
    }
}

# Output the public IPs and connection strings for both servers
output "server_details" {
    value = {
        for k, instance in aws_instance.windows_server : k => { 
            public_ip     = instance.public_ip
            name          = instance.tags["Name"]
            rdp_connection = "mstsc /v:\${instance.public_ip}:3389"
        }
    }
    description = "Connection details for all Windows Server instances"
}`,
        },
        {
          title: 'Ansible: Updating pihole remotely',
          file: 'updatepihole.yml',
          lang: 'ansible',
          code: `- name: Update Pi-hole Web Interface
  hosts: piholevpnserver
  become: yes
  become_method: sudo

  tasks:
    - name: Update Pi-hole
      command: pihole -up
      register: update_output

    - name: Display Pi-hole Update Output
      debug:
        var: update_output.stdout_lines`,
        },
        {
          title: 'PowerShell: Checking the status of entraid users',
          file: 'checkuserstatusHybrid.ps1',
          lang: 'powershell',
          code: `param(

    [parameter(Mandatory=$true)]

    [string]$UserUPN

)

 

Import-Module ActiveDirectory

Import-Module MSAL.PS

 

$null = Get-PSSession | Remove-PSSession

[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12

 

$AppId = Get-AutomationVariable -Name 'APP-Automation- -ClientID'

$TenantId = Get-AutomationVariable -Name 'organizationTenantId'

$ClientSecret = Get-AutomationVariable -Name 'APP-Automation- ClientSecret'




$MsalToken = Get-MsalToken -TenantId $TenantId -ClientId $AppId -ClientSecret ($ClientSecret | ConvertTo-SecureString -AsPlainText -Force) -ForceRefresh

 

Connect-Graph -AccessToken $MsalToken.AccessToken

 

# Authenticate to Graph API

 

$clientId = Get-AutomationVariable -Name 'APP-Automation-ClientID'

$clientSecret = Get-AutomationVariable -Name 'APP-Automation-ClientSecret'

$tenantId = "yourorganization.onmicrosoft.com"

 

$tokenBody = @{

    Grant_Type    = "client_credentials"

    Scope         = https://graph.microsoft.com/.default

    Client_Id     = $clientId

    Client_Secret = $clientSecret

}

 

$tokenResponse = Invoke-RestMethod -Uri https://login.microsoftonline.com/$tenantId/oauth2/v2.0/token -Method POST -ContentType "application/x-www-form-urlencoded" -Body $tokenBody

$accessToken = $tokenResponse.access_token

 

function Get-SignInLogs {

    param(

        [string]$UserUPN,

        [string]$Uri,

        [bool]$nonInteractive = $false

    )

 

$headers = @{

        'Authorization' = "Bearer $accessToken"

    }

 

        try {

 

            $SigninLogs = Invoke-RestMethod -Uri $Uri -Headers $headers -Method Get -ErrorAction Stop

 

            if (!$SigninLogs -or $SigninLogs.value.Count -eq 0) {

                Write-Output "User $UserUPN does not exist in Azure or no logs exist for them in Azure"

                Write-Output "----------------------------------------------------------------------"

            } else {

                $SigninData = $SigninLogs.value

 

                foreach ($entry in $SigninData) {

                    $status = $entry.status

                    $errorCode = $status.errorCode

                    $failureReason = $status.failureReason

                    $createdDateTime = $entry.createdDateTime

                    $appName = $entry.resourceDisplayName

 

                    if ($errorCode -eq 0) {

                        Write-Output "Login attempt on $createdDateTime : User $UserUPN succeeded."

                       

                        if ($nonInteractive -eq $true -And $appName -ne 'NotSet') {

                            Write-Output "Application used: $appName"

                        } elseif ($nonInteractive -eq $true -And $appName -eq 'NotSet') {

                            Write-Output "Application used: Application not associated"

                        }

                       

                    } else {

                        Write-Output "Login attempt on $createdDateTime : User $UserUPN failed."

                        if ($failureReason) {

                            Write-Output "Failure Reason: $failureReason"

                        }

                        if ($additionalDetails) {

                            Write-Output "Additional Details: $additionalDetails"

                        }

                    }

                    Write-Output "----------------------------------------------------------------------"

                }

            }

    } catch {

            Write-Output "An error occured while trying to retrieve signin logs."

            Write-Output " Error details: $($_.Exception.Message) "

            if ($_.Exception.InnerException) {

                Write-Output " inner exception: $($_.Exception.InnerException.Message)"

            }

        }

}

 

function Get-AuditLogInfo {

    param (

        [string]$UserUPN,

        [string]$Filter

    )

 

    $finalArray = @()

    $logsFullInfo = Get-MgAuditLogDirectoryAudit -Filter $Filter -All

 

    foreach ($log in $logsFullInfo) {

        $event = [PSCustomObject]@{

            DateTime = $log.ActivityDateTime

            UPN = $log.TargetResources.UserPrincipalName

            directoryId = $log.Id

        }

        $finalArray += $event

    }

 

    $filteredArray = $finalArray | Where-Object { $_.UPN -eq $UserUPN } | Select-Object -ExpandProperty DateTime -First 1

    return $filteredArray

}

 

Write-Output "                                                                      "

Write-Output "                                                                      "

 

$User = Get-ADUser -Filter { UserPrincipalName -eq $UserUPN } -Properties LockedOut, Enabled

 

Write-Output "Active Directory checks"

Write-Output "----------------------------------------------------------------------"

if ($User -eq $null) {

    Write-Output "User $UserUPN not found. Please double check the users UPN and that you ran this script in Hybrid."

} else {

 

        if ($User.Enabled -eq "True") {

            Write-Output "The account $UserUPN is Enabled in AD."

        }

        else {

            Write-Output "The account $UserUPN is Disabled in AD."

        }

 

        Write-Output "----------------------------------------------------------------------"

 

        if ($User.LockedOut -eq "True") {

            Write-Output "The account $UserUPN is Locked out in AD."

        }

        else {

            Write-Output "The account $UserUPN is not Locked out in AD."

        }

}

Write-Output "----------------------------------------------------------------------"

Write-Output "                                                                      "

 

Write-Output "                                          "

Write-Output "Azure last 3 interactive signin attempts."

Write-Output "----------------------------------------------------------------------"

# Usage of the function for interactive sign-ins

Get-SignInLogs -UserUPN $UserUPN -Uri https://graph.microsoft.com/v1.0/auditLogs/signIns?\`$filter=userPrincipalName eq '$UserUPN'&\`$top=3

 

Write-Output "                                          "

Write-Output "Azure last 3 noninteractive signin attempts."

Write-Output "----------------------------------------------------------------------"

# Usage of the function for non-interactive sign-ins

#This uses beta api at some point this will be shifted to the v1.0 api when microsoft moves it

# Also this part of the script may break more often than others since it is in beta, but there is no other way to get noninteractive signins.

Get-SignInLogs -UserUPN $UserUPN -Uri https://graph.microsoft.com/beta/auditLogs/signIns?\`$filter=userPrincipalName eq '$UserUPN'&\`$top=3 -nonInteractive $true

 

Write-Output "                                                                      "

Write-Output " MFA Jail check for the last 30 days Only"

Write-Output "----------------------------------------------------------------------"

 

$FraudReportedFilter = "activityDisplayName eq 'Fraud reported - user is blocked for MFA'"

#$FraudReportedFilter = "activityDisplayName eq 'Add blocked user'"

$ClearBlockFilter = "activityDisplayName eq 'Clear block on user'"

 

$filteredFraudArray = Get-AuditLogInfo -UserUPN $UserUPN -Filter $FraudReportedFilter

 

# Determine the user's status

if ($filteredFraudArray) {

    Start-Sleep -Seconds 20

 

    $filteredclearArray = Get-AuditLogInfo -UserUPN $UserUPN -Filter $ClearBlockFilter

 

    # Check if DateTime fields are not null or empty

    $fraudDateTime = [datetime]$filteredFraudArray

    $clearDateTime = [datetime]$filteredclearArray

   

 

        if ($clearDateTime -gt $fraudDateTime) {

            Write-Output "User $UserUPN has not been placed in mfajail the last 30 days."

 

        } else {

            Write-Output "User $UserUPN is currently in mfajail."

        }

 

    } else {

        Write-Output "User $UserUPN has not been placed in mfajail the last 30 days."

    }

 

Write-Output "----------------------------------------------------------------------"

 

# Kill all sessions

Disconnect-MgGraph`,
        },
        {
          title: 'Bash: Updating Dynudns',
          file: 'dynudnsupdate.sh',
          lang: 'bash',
          code: `curl "https://api.dynu.com/nic/update?username="dynudnsusername"&password="dynudnsapipw""

echo`,
        },
      ],
    };
  },
  computed: {
    memberSince() {
      if (!this.user || !this.user.created_at) return '';
      return new Date(this.user.created_at).toLocaleDateString('en-US');
    },
    tokenizedSamples() {
      return this.samples.map((sample) => ({ ...sample, lines: toLines(sample) }));
    },
  },
  mounted() {
    // Refresh the camera image every second, like the original app
    this.refreshTimer = setInterval(() => {
      if (this.selectedCamera) {
        this.selectedCamera.largeUrl =
          this.selectedCamera.largeUrl.split('?')[0] + '?timestamp=' + Date.now();
      }
    }, 1000);

    this.slideTimer = setInterval(() => {
      this.currentSlide = (this.currentSlide + 1) % this.aiSlides.length;
    }, 5000);
  },
  unmounted() {
    clearInterval(this.refreshTimer);
    clearInterval(this.slideTimer);
  },
  methods: {
    isOpen(index) {
      return !!this.openPanels[index];
    },
    toggle(index) {
      this.openPanels[index] = !this.openPanels[index];
      if (index === 2 && this.isOpen(2)) {
        this.$nextTick(this.initStar);
      }
    },

    // ---- OHGO camera app ----
    applySelectedCamera() {
      if (this.cameraIndex === null || !cameras[this.cameraIndex]) return;
      this.selectedCamera = { ...cameras[this.cameraIndex] };
    },
    selectRandomCamera() {
      this.cameraIndex = Math.floor(Math.random() * cameras.length);
      this.applySelectedCamera();
    },
    handleImageError() {
      console.warn('Image failed to load. Trying another random camera.');
      this.selectRandomCamera();
    },

    // ---- Github app ----
    async getProfile() {
      this.ghError = null;
      this.user = null;
      const name = this.username.trim() || 'testing42';
      try {
        const res = await fetch(`https://api.github.com/users/${encodeURIComponent(name)}`);
        if (!res.ok) throw new Error('not found');
        this.user = await res.json();
      } catch {
        this.ghError = `Error fetching profile for "${name}".`;
      }
    },

    // ---- 3D star (lazy-loads three.js the first time the panel opens) ----
    async initStar() {
      if (this.starStarted) return;
      const container = this.$refs.starContainer;
      if (!container) return;
      this.starStarted = true;

      const THREE = await import('three');
      const { GLTFLoader } = await import('three/examples/jsm/loaders/GLTFLoader.js');
      const { OrbitControls } = await import('three/examples/jsm/controls/OrbitControls.js');

      const scene = new THREE.Scene();
      const camera = new THREE.PerspectiveCamera(
        75,
        container.clientWidth / container.clientHeight,
        0.1,
        1000
      );

      const renderer = new THREE.WebGLRenderer({ alpha: true });
      renderer.setSize(container.clientWidth, container.clientHeight);
      container.appendChild(renderer.domElement);

      scene.add(new THREE.AmbientLight(0xf2f2f2, 4));

      const controls = new OrbitControls(camera, renderer.domElement);
      controls.autoRotate = true;
      controls.autoRotateSpeed = 4;

      new GLTFLoader().load(
        new URL('../assets/starp.glb', import.meta.url).href,
        (gltf) => {
          scene.add(gltf.scene);
          gltf.scene.scale.set(3, 3, 3);
          camera.position.z = 5;
          const animate = () => {
            requestAnimationFrame(animate);
            controls.update();
            renderer.render(scene, camera);
          };
          animate();
        },
        undefined,
        (err) => {
          console.error('An error occurred while loading the model:', err);
          this.starStarted = false;
        }
      );
    },

    // ---- copy button ----
    async copy(code, index) {
      try {
        await navigator.clipboard.writeText(code);
        this.copiedIndex = index;
        setTimeout(() => (this.copiedIndex = null), 2000);
      } catch (e) {
        // Clipboard API unavailable (e.g. insecure context) — ignore
      }
    },
  },
};
</script>

<style scoped>
.sample {
  background: #17171f;
  border: 1px solid rgb(255 255 255 / 0.1);
  border-radius: 1rem;
  overflow: hidden;
  transition: border-color 0.3s ease;
}
.acc-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.5rem;
  text-align: left;
  font-weight: 600;
  transition: background-color 0.2s ease;
}
.acc-btn:hover {
  background: rgb(255 255 255 / 0.05);
}
.toggle {
  color: #c084fc;
  font-size: 1.25rem;
  transition: transform 1s ease;
}
.acc-open-parent .toggle {
  transform: rotate(180deg);
}
.acc-panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 1s ease;
}
.acc-panel.acc-open {
  grid-template-rows: 1fr;
}
.acc-inner {
  overflow: hidden;
  min-height: 0;
}

/* ---------- code viewer, styled like an editor ---------- */
.ide {
  background: #0b0b10;
  border: 1px solid rgb(255 255 255 / 0.08);
  border-radius: 0.75rem;
  overflow: hidden;
}
.ide-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.5rem 0.75rem;
  background: #15151d;
  border-bottom: 1px solid rgb(255 255 255 / 0.08);
}
.ide-dot {
  width: 0.75rem;
  height: 0.75rem;
  border-radius: 9999px;
  flex-shrink: 0;
}
.ide-code {
  width: 100%;
  border-collapse: collapse;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, 'Liberation Mono', monospace;
  font-size: 0.8125rem;
  line-height: 1.5rem;
}
.ide-ln {
  width: 1%;
  padding: 0 0.75rem;
  text-align: right;
  white-space: nowrap;
  color: #4d4d60;
  background: #0e0e14;
  border-right: 1px solid rgb(255 255 255 / 0.06);
  user-select: none;
}
.ide-src {
  padding: 0 1rem;
  white-space: pre;
  color: #e2e8f0;
}
.ide-empty {
  padding: 1rem;
  color: #6b7280;
  font-size: 0.875rem;
  font-style: italic;
}
.ide-code tr:hover .ide-ln {
  color: #c084fc;
}
.ide-code tr:hover .ide-src {
  background: rgb(255 255 255 / 0.035);
}

/* token colours, close to VS Code's dark scheme */
.tk-comment { color: #6a9955; font-style: italic; }
.tk-string { color: #ce9178; }
.tk-variable { color: #9cdcfe; }
.tk-param { color: #9cdcfe; }
.tk-member { color: #4fc1ff; }
.tk-cmdlet { color: #dcdcaa; }
.tk-keyword { color: #569cd6; }
.tk-number { color: #b5cea8; }
</style>
