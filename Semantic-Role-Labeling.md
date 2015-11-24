* Write a method that returns the argument candidates of the predicate using the higher-order pruning. Create a wiki page called Semantic Role Labeling and post your answer.

{
    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)

    {
        // TODO: return argument candidates using the higher-order pruning.

        List<NLPNode> list = new ArrayList<>();
        NLPNode head = nodes[predicateID], node = null;

        while(head != null){
            for(NLPNode candidate : head.getDependentList())
                if(candidate != node) list.add(candidate);
            node = head; head = head.getHead();
        }

        return list;
    }
}