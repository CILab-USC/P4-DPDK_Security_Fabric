<header class="hkb-article__header">
				<h1 class="hkb-article__title" itemprop="headline">Virtual Labs on P4-DPDK Security Applications</h1>
			</header>
   
<body class="ht_kb-template-default single single-ht_kb postid-5016 single-format-standard wp-embed-responsive ht-kb" itemscope="" itemtype="https://schema.org/WebPage" data-spy="scroll" data-offset="30" data-target="#navtoc" data-new-gr-c-s-check-loaded="14.1196.0" data-gr-ext-installed="">
	
<p>These labs provide a hands-on experience on implementing cybersecurity applications on P4-DPDK. The lab library explains topics that include the basics of P4, implementing stateful packet filters, devising in-network mitigation schemes for TCP SYN flood, and others. </p>

<p>The Cyberinfrastructure Lab (CILab) at the University of South Carolina (USC) has developed step-by-step hands-on lab experiments on DPDK using the P4 language. </p>

<p>The <a href="https://github.com/CILab-USC/P4-DPDK_Security_Fabric">lab library</a> consists of the following experiments:</p>

<ul class="wp-block-list">
<li><a href="https://github.com/CILab-USC/P4-DPDK_Security_Fabric/blob/main/Limiting_the_Impact_of_SYN_Flood_by_Probabilistically_Dropping_Packets.ipynb">Lab 1</a> – 
  Limiting the Impact of SYN Flood by Probabilistically Dropping Packets: This lab introduces the TCP SYN flood attack and provides the steps to implement a P4 program that mitigates the attack. To mitigate this attack, the user will define a policy to drop a percentage of packets when the number of received SYN packets per second exceeds a predefined threshold. </li>

<li><a href="https://github.com/CILab-USC/P4-DPDK_Fabric/blob/main/lab2_P4_programmable_building_blocks_with_the_PNA_architecture.ipynb">Lab 2</a> – 
  P4 Program Building Blocks with the PNA Architecture: This lab provides guidance to the process of building the P4 coding blocks compatible with the PNA architecture that will be compiled into a DPDK pipeline.</li>

</ul>

<p><strong>Acknowledgements</strong></p>



<p><em>The lab documentation and notebooks are provided by The Cyberinfrastructure Lab at the University of South Carolina (<a href="https://research.cec.sc.edu/cyberinfra">https://research.cec.sc.edu/cyberinfra</a>). This work is in part funded by NSF grants #2417823 and #2118311.</em></p>



<figure class="wp-block-image size-full is-resized"><img decoding="async" src="https://learn.fabric-testbed.net/wp-content/uploads/2023/08/usc-logo.png" alt="" class="wp-image-5021" style="width:311px;height:81px" width="311" height="81" srcset="https://learn.fabric-testbed.net/wp-content/uploads/2023/08/usc-logo.png 486w, https://learn.fabric-testbed.net/wp-content/uploads/2023/08/usc-logo-300x78.png 300w, https://learn.fabric-testbed.net/wp-content/uploads/2023/08/usc-logo-50x13.png 50w, https://learn.fabric-testbed.net/wp-content/uploads/2023/08/usc-logo-60x16.png 60w, https://learn.fabric-testbed.net/wp-content/uploads/2023/08/usc-logo-100x26.png 100w" sizes="(max-width: 311px) 100vw, 311px"></figure>

			
