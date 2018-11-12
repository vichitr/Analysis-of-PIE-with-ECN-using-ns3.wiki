## Buffer-bloat Problem
- Buffers are present to ensure smooth communication between a fast network and a slow network. 

- Act like shock absorbents and delay packets in the fast network so that the slow network can keep up with the packets. 

- Affects channel bandwidth.

- Excess buffers in the network cause high latency and latency variation.

- Solved by various Active Queue Management algorithms.


References:

<ol>
	<li> https://tools.ietf.org/html/rfc8033 </li>
	<li> https://en.wikipedia.org/wiki/Bufferbloat </li>
</ol>

## PIE
- Proportional Integral Controller Enhanced.

- It's an AQM algorithm which provides solution for buffer bloat problem.

- Similar to RED, drops packet randomly during enqueuing.

- Drops packets based on queuing latency instead of queue length.

- Queue latency is calculated using queue length and dequeue rate.

- Drop probability is reduced if queuing latency is below a threshold limit.

### The Basic Pie Scheme

PIE is comprised of three simple basic components:

### Random dropping at enqueuing
PIE randomly drops a packet upon its arrival to a queue according to a drop probability, PIE->drop_prob_, that is obtained from the
drop-probability-calculation component.To ensure that PIE is "work conserving", we bypass the random drop if the latency sample, PIE->qdelay_old_, is smaller than half of the target latency value (QDELAY_REF) when the drop probability is not too high (i.e., PIE->drop_prob_ < 0.2), or if the queue has less than a couple of packets.

### Drop probability Calculation
The PIE algorithm periodically updates the drop probability based on the latency samples -- not only the current latency sample but also whether the latency is trending up or down.When a congestion period ends, we might be left with a high drop probability with light packet arrivals.  Hence, the PIE algorithm includes a mechanism by which the drop probability decays exponentially (rather than linearly) when the system is not congested. This would help the drop probability converge to 0 more quickly, while the PI controller ensures that it would eventually reach zero.

### Latency calculation.
The PIE algorithm uses latency to calculate drop probability in one
   of two ways:

   -  It estimates the current queuing latency using Little's law (see
      Section 5.2 for details):

         current_qdelay = queue_.byte_length()/dequeue_rate;

   -  It may use other techniques for calculating queuing latency, e.g.,
      time-stamp the packets at enqueue, and use the timestamps to
      calculate latency during dequeue.

### Burst Tolerance
PIE allows bursts of traffic that create finite-duration events in which current queuing latency exceeds QDELAY_REF without triggering packet drops. The burst allowance, noted by PIE->burst_allowance_, is initialized to MAX_BURST. As long as PIE->burst_allowance_ is above zero, an incoming packet will be enqueued, bypassing the random drop process. During each update instance, the value of PIE->burst_allowance_ is decremented by the update period, T_UPDATE, and is bottomed at 0. When the congestion goes away -- defined here as PIE->drop_prob_   equals 0 and both the current and previous samples of estimated latency are less than half of QDELAY_REF -- PIE->burst_allowance_ is reset to MAX_BURST.

References:
<ol>
	<li> https://tools.ietf.org/html/rfc8033 </li>
	<li> https://tools.ietf.org/html/draft-ietf-aqm-pie-10 </li>
</ol>

## ECN
- Explicit Congestion Notification.

- ECN allows end-to-end notification of network congestion without dropping packets.

- ECN reduces the number of packets dropped by a TCP connection, which, by avoiding a re-transmission, reduces latency and especially jitters.

- An ECN-aware router may set a mark in the IP header instead of dropping a packet in order to signal impending congestion.


<ul>
	<li>
	ECN uses the two least significant (right-most) bits of the DiffServ field in the IPv4 or IPv6 header to encode four different code points:
	<ul>
		<li>00 – Non ECN-Capable Transport, Non-ECT</li>
		<li>10 – ECN Capable Transport, ECT(0)</li>
		<li>01 – ECN Capable Transport, ECT(1)</li>
		<li>11 – Congestion Encountered, CE.</li>
	</ul>
	</li>
</ul>

References:
<ol>
	<li> https://en.wikipedia.org/wiki/Explicit_Congestion_Notification </li>
	<li> https://tools.ietf.org/html/rfc3168</li>
</ol>

## ECN with PIE

PIE MAY support ECN by marking (rather than dropping) ECN-capable packets. RFC8033 introduces an additional threshold   called ```mark_ecnth```, which acts as a safeguard: if the calculated drop probability exceeds ```mark_ecnth```, PIE reverts to packet-dropping for ECN-capable packets. The variable ```mark_ecnth``` SHOULD be set to 0.1 (10%).
*  To support ECN, the "random drop with a probability of ```PIE->drop_prob_```" function in the "random dropping" block is changed to the following:
  * Upon a packet enqueue:
```
        if rand() < PIE->drop_prob_:
            if PIE->drop_prob_ < mark_ecnth && ecn_capable_packet == TRUE:             
                mark packet;          
            else             
                drop packet;
```