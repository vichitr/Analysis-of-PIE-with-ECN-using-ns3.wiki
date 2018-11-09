`
//Called on each packet arrival     
enque(Packet packet) {          
    if (PIE->drop_prob_ == 0 && current_qdelay < QDELAY_REF/2 && PIE->qdelay_old_ < QDELAY_REF/2) {
        PIE->burst_allowance_ = MAX_BURST;          
    }          
    if (PIE->burst_allowance_ == 0 && drop_early() == DROP) {                   
        drop(packet);          
    } 
    else {                   
        queue_.enque(packet);          
    }     
}
`