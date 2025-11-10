# EfficientStack
Efficient stack for arbitrary mixed types

## Use Case
A simple C++ class that allows to push arbitrary objects.
This class is useful when traversing trees or DAG and depending on the node type a different struct is pushed on the stack.

## Usage

Any type of object can be pushed on the stack. The object will be moved if possible.

```
stack.push(42);
stack.push(42.0);
stack.push(std::string("HelloWorld!");
```

The type or size of the objects is not stored. It is up to the application to pop the correct types in the correct order.

```
auto helloWorld=stack.pop<std::string>();
// stack.pop<int>(); would be UB
auto fortytwo_double=stack.pop<double>();
auto fortytwo_int=stack.pop<int>();
```

It is possible to receive the top element, or check if the stack is empty.

```
if (!stack.empty()) {
  // Assuming the top element is an int.
  auto& top=stack.top<int>();
  // top is reference that is valid until the object is poped,
  // even if more objects get pushed on the stack.
  // push will return a reference to the object just pushed on the stack.
}
```

## Details

The stack will internally store the data in a forward list of memory blocks. 

For finetuning the size of the blocks (not yet allocated) can be set using set_block_size(size_t), and the number of reserve blocks to be kept even if empty, can be set using set_reserve_block_count(size_t).
When pushing an element that is larger than the block size a block with exactly the size required is created.

