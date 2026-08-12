# Remove-Duplicates-from-Sorted-List-II
class ListNode:
    def __init__(self,val=0,next=None):
        self.val=val
        self.next=next
def deleteDuplicates(head):
    dummy=ListNode(0)
    dummy.next=head
    prev=dummy
    r=head
    while r:
        if r.next and r.val==r.next.val:
            while r.next and r.val==r.next.val:
                r=r.next
            prev.next=r.next
        else:
            prev=prev.next
        r=r.next
    return dummy.next
arr=list(map(int,input("Enter elements:").split()))
head=None
tail=None
for x in arr:
    new_node=ListNode(x)
    if head is None:
        head=new_node
        tail=new_node
    else:
        tail.next=new_node
        tail=new_node
head=deleteDuplicates(head)
while head:
    print(head.val,end=" ")
    head=head.next
