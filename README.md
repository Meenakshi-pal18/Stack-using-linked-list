# Stack-using-linked-list
/* Structure of linked list Node
class Node {
  public:
    int data;
    Node* next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
};
*/
class myStack {

  public:
   list<int>ll;
    myStack() {
        // Initialize your data members
    }

    bool isEmpty() {
        return ll.size()==0;
        // check if the stack is empty
    }

    void push(int x) {
        ll.push_front(x);
        // Adds an element x at the top of the stack
    }

    void pop() {
       // int ans=ll.front();
       if(!ll.empty())
         ll.pop_front();
       // return ans;
        // Removes the top element of the stack
    }

    int peek() {
        if(ll.empty())
        return -1;
        return ll.front();
        // Returns the top element of the stack
        // If stack is empty, return -1
    }

    int size() {
        return ll.size();
        // Returns the current size of the stack.
    }
};
