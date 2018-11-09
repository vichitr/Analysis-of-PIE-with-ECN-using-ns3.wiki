```
//Called on each packet arrival     
enque(Packet packet) {          
    if (queue_.byte_length() + packet.size() > TAIL_DROP) {                 
        drop(packet);                 
        PIE->accu_prob_ = 0;          
    } 
    else if (PIE->active_ == TRUE && drop_early() == DROP && PIE->burst_allowance_ == 0) {                 
        if (PIE->drop_prob_ < MAX_ECNTH && packet.ecn() == TRUE)                       
            mark(packet);                 
        else                       
            drop(packet);                       
            PIE->accu_prob_ = 0;          
    } 
    else {                 
        queue_.enque(packet);          
    }
          
    //If the queue is over a certain threshold, turn on PIE          
    if (PIE->active_ == INACTIVE && queue_.byte_length() >= TAIL_DROP/3) {
                       
        PIE->active_ = ACTIVE;               
        PIE->qdelay_old_ = 0;               
        PIE->drop_prob_ = 0;               
        PIE->in_measurement_ = TRUE;               
        PIE->dq_count_ = 0;               
        PIE->avg_dq_time_ = 0;               
        PIE->last_timestamp_ = now;               
        PIE->burst_allowance_ = MAX_BURST;               
        PIE->accu_prob_ = 0;               
        PIE->measurement_start_ = now;          
    }
    //If the queue has been idle for a while, turn off PIE          
    //Reset counters when accessing the queue after some idle          
    //period if PIE was active before          
    if ( PIE->drop_prob_ == 0 && PIE->qdelay_old_ == 0 && current_qdelay == 0) {               
        PIE->active_ = INACTIVE;               
        PIE->in_measurement_ = FALSE;          
    }
}


drop_early() {
    //PIE is active but the queue is not congested: return ENQUE         
    if ( (PIE->qdelay_old_ < QDELAY_REF/2 && PIE->drop_prob_ < 0.2) || (queue_.byte_length() <= 2 * MEAN_PKTSIZE) ) {
        return ENQUE;         
    }
    if (PIE->drop_prob_ == 0) {                  
        PIE->accu_prob_ = 0;         
    }
    //For practical reasons, drop probability can be further scaled         
    //according to packet size, but one needs to set a bound to         
    //avoid unnecessary bias

    //Random drop         
    PIE->accu_prob_ += PIE->drop_prob_;         
    if (PIE->accu_prob_ < 0.85)             
        return ENQUE;         
    if (PIE->accu_prob_ >= 8.5)             
        return DROP;                 

    double u = random();         
    if (u < PIE->drop_prob_) {                      
        PIE->accu_prob_ = 0;                      
        return DROP;         
    } else {                      
        return ENQUE;         
    }      
}

