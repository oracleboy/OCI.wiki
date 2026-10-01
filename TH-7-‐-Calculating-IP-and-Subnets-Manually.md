# Calculating IP Addresses and Subnets Manually

When learning networking for OCI (Oracle Cloud Infrastructure), understanding how to calculate IP addresses and subnets manually is important. Let's learn step by step with examples.

<html>
<body>
<!--StartFragment--><h2 class="w6asjq_TextBase GgxHUa_Title PDq2pG_selectionAnchorContainer" data-d-component="title" data-d-size="lg" data-d-weight="semibold">1. Understand an IP address<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h2><p class="w6asjq_TextBase _85PZeG_Text" data-d-component="text">An IPv4 address contains 32 bits, divided into four octets of 8 bits each.</p><p class="w6asjq_TextBase _85PZeG_Text" data-d-component="text">Example:</p><p class="w6asjq_TextBase _85PZeG_Text" data-d-component="text"><code class="er4J8W_Code" data-d-component="code">192.168.1.10</code></p><div class="_6IUVGW_TableFrame" data-d-column-sizing="auto" data-d-component="table">


<html>
<body>
<!--StartFragment--><h2 class="w6asjq_TextBase GgxHUa_Title PDq2pG_selectionAnchorContainer" data-d-component="title" data-d-size="lg" data-d-weight="semibold">2. Convert decimal to binary<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h2><p class="w6asjq_TextBase _85PZeG_Text" data-d-component="text">Each octet uses these binary place values:</p><div class="oIb9lq_Box" data-d-component="box" data-d-direction="col" data-d-has-border=""><p class="w6asjq_TextBase _85PZeG_Text" data-d-component="text" data-d-weight="semibold">Binary place values</p><div class="_6IUVGW_TableFrame" data-d-column-sizing="auto" data-d-component="table">
128 | 64 | 32 | 16 | 8 | 4 | 2 | 1

Example: Convert 192 into binary.

192 = 128 + 64

So, the bits for 128 and 64 are 1.

All remaining bits are 0.


