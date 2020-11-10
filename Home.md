Welcome to the SecurityTrails-PHP-Wrapper wiki!

### checkPing()

The checkPing API call is the first call any project must use to check if they are able to “ping” or “contact” the SecurityTrails API™, running this API call ensures that your project is able to reach the SecurityTrails API™

This function requires no parameters to be passed to it.

### checkUsage()

The checkUsage API call is very handy to check how many API credits you have left over in the SecurityTrails API™, running this API call will return back the number of API queries made this month as well as the remaining API credits you have in your account.

This function requires no parameters to be passed to it.

### getCompanyAssociatedIPs($domain)

The getCompanyAssociatedIPs API call is used to return back any IPs which are associated with a company via it’s domain.

This function requires 1 parameter to be passed to it,

1. `$domain` - which is the company’s domain you are looking up.

### getDomainTags($domain)

The getDomainTags API call is used to return back any associated tags a domain has.

This function requires 1 parameter to be passed to it,

1. `$domain` - which is the domain you are looking up the tags for.


### getSSLCertificatesPages($domain, $include_subdomains, $status, $page_number)

The getSSLCertificatePages API call returns back current and historical SSL certificate information for the domain being looked up.

This function requires 4 parameters to be passed to it,
1. `$domain` -- The domain you are looking up
2. `$include_subdomains` -- If you wish to look up historical subdomain SSL information
3. `$status` -- This can be 3 options, “valid”, “all” or “expired” depending on the certificate status being looked up.
4. `$page_number` -- Number of pages of results to return back, domains may have multiple pages of historical information.

### getSSLCertificatesStream($domain, $include_subdomains, $status)

The getSSLCertificatesStream API call is similar to the getSSLCertificatePages API call but streams back all the information available and not in pages.

This function requires 4 parameters to be passed to it,
1. `$domain` -- The domain you are looking up
2. `$include_subdomains` -- If you wish to look up historical subdomain SSL information
3. `$status` -- This can be 3 options, “valid”, “all” or “expired” depending on the certificate status being looked up.


### getIPNeighbors($ip_address)
The getIPNeighbors API call is used to return back neighbors in an IP range of the IP being queried.

This function requires 1 parameter to be passed to it,
1. `$ip_address` -- The IP Address  you are looking up neighbors for.


### getIPWHOIS($ip_address)
The getIPWhois API call is used to return back information about an IP Address, such as which ISP the IP address belongs to.

This function requires 1 parameter to be passed to it,
1. `$ip_address` -- The IP Address you are looking up the WHOIS for.

### getIPUseragents($ip_address)

The getIPUseragents API call is used to return back the user agents seen during the last 30 days for a specific IP Address.

This function requires 1 parameter to be passed to it,
1. `$ip_address` -- The IP Address you are looking up the user agents seen.


### getFirehoseCertificateTransparency($start_time, $end_time)

The getFirehoseCertificateTransparency API call is used to stream Certificate Transparency entries.

This function requires 2 parameters to be passed to it,
1. `$start_time` -- The start time to look up in unixtimestamp format
2. `$end_time` -- The end time to lookup in unixtimestamp format

