11/12/26
Nmap NSE (Nmap Scripting Engine): Auxiliary Scripts in Nmap Used to try to get more information about your target.

- Some scripts and Boolean operators:
  
    1. Operators
    Operator   Meaning                      Example
    and      Both conditions must match   vuln and safe
    or       Either condition can match   vuln or safe
    not      Excludes a category          not intrusive
    ()       Groups conditions            (vuln or safe) and not intrusive
  
    2. Main Nmap NSE categories
  
    auth        Authentication-related scripts
    broadcast   Discover hosts using broadcast requests
    brute       Brute-force authentication attempts
    default     Default NSE scripts (-sC)
    discovery   Discover services, hosts and information
    dos         Denial-of-service testing
    exploit     Exploitation attempts
    external    Uses external services
    fuzzer      Sends unexpected or malformed data
    intrusive   May affect target services
    malware     Detects malware infections or backdoors
    safe        Generally non-intrusive scripts
    version     Service version-related scripts
    vuln        Vulnerability detection
