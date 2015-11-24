    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
    {
        // TODO: return argument candidates using the higher-order pruning.
        NLPNode cur = nodes[predicateID], next = null;
        List<NLPNode> list = new ArrayList<>();

        while(cur != null){
            for(NLPNode candidate : cur.getDependentList()){
                if(next != null && candidate != next){
                    list.add(candidate);
            }
            next = cur; 
            cur = cur.getHead();
        }
        return list;
    }