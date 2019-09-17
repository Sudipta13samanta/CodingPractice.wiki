    void detectAndRemoveLoop(Node head2) {		
                List<Node> list = new ArrayList<>();
		Node current = head2;
		Node previous = null;
		while(current != null) {
			
			if(list.contains(current)) {
				break;
			}else {
				list.add(current);
			}
			
			previous = current;
			current = current.next;
			
		}
		
		previous.next = null;
	}