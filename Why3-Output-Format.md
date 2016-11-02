**This section is subject to heavy change as WhyR is refactored and expanded!**

This page details the public interface that WhyR generates in its Why3 output.

## LLVM Integers

The model used in for LLVM integers in WhyR is interchangeable. However, the theories used for the model must have the following public interface, split up into the following theories:

* I<strong>T</strong>
 * type i<strong>t</strong>
 * constant size : int
 * constant max_int : int
 * constant two_power_size : int
 * constant undef : i<strong>t</strong>
 * function to_uint i<strong>t</strong> :int
 * function to_int i<strong>t</strong> :int
 * function of_int int :i<strong>t</strong>
 * function add i<strong>t</strong> i<strong>t</strong> :i<strong>t</strong>
   * Same for sub, mul, sdiv, srem, udiv, urem; as corresponding to LLVM instructions
 * predicate ule i<strong>t</strong> i<strong>t</strong>
   * Same for sle, ugt, etc.; as corresponding to LLVM icmp instructions
 * function bw_and i<strong>t</strong> i<strong>t</strong> :i<strong>t</strong>
   * same for bw_or and bw_xor
 * function bw_not i<strong>t</strong> :i<strong>t</strong>
 * function lsl i<strong>t</strong> int :i<strong>t</strong>
   * Same for lsr and asr

## LLVM Floats

The model used in for LLVM floatsin WhyR is interchangeable. However, the theories used for the model must have the following public interface, split up into the following theories:

* Float
 * type float
 * constant size : int
 * constant min : real
 * constant max : real
 * constant max_representable_integer : int
 * function to_real Rounding.mode float :real
 * function of_real Rounding.mode real :float
 * predicate is_finite float
 * predicate is_infinite float
 * predicate is_NaN float
 * function fadd Rounding.mode float float :float
   * Same for fsub, fmul, fdiv, frem; as corresponding to LLVM instructions
 * predicate oeq float float
   * Same for ogt, ord, ugt, etc.; as corresponding to LLVM fcmp instructions

For LLVM's double type, replace `Float` with `Double` and `float` with `double`.

## LLVM Arrays

The theories used for the model for LLVM arrays must have the following public interface, split up into the following theories:

* Array<strong>T</strong>_<strong>n</strong>
 * type a<strong>t</strong>_<strong>n</strong>
 * constant elem_num : int
 * constant size : int
 * constant elem_size : int
 * function ([]) a<strong>t</strong>_<strong>n</strong> int :<strong>t</strong>
 * function ([=]) a<strong>t</strong>_<strong>n</strong> int <strong>t</strong> :a<strong>t</strong>_<strong>n</strong>

## LLVM Pointers and the Memory Model

The memory model used in WhyR is interchangeable. However, the theories used for the model must have the following public interface, split up into the following theories:

* State 
 * type state
 * constant blank_state : state
* <strong>T</strong>P 
 * type <strong>t</strong>p
 * constant null: <strong>t</strong>p
 * constant elem_size : int
 * constant size : int
 * function load state <strong>t</strong>p :<strong>t</strong>
 * function store state <strong>t</strong>p *t* :state
 * function offset_pointer <strong>t</strong>p int :<strong>t</strong>p
 * function to_ptrint <strong>t</strong>p :i64
 * function of_ptrint i64 :<strong>t</strong>p
* Pointer 
 * predicate separated <strong>a</strong>p int <strong>b</strong>p int
 * function cast <strong>a</strong>p :<strong>b</strong>p
 * predicate valid_read state <strong>a</strong>p int
 * predicate valid_write state <strong>a</strong>p int
* Alloc 
 * function alloc state int :(state, <strong>t</strong>p)
 * predicate allocated_before state <strong>t</strong>p
 * predicate allocated_after state <strong>t</strong>p
* MemorySet
 * type mem_set <strong>t</strong>
 * constant empty : mem_set <strong>t</strong>
 * function add <strong>t</strong>p (mem_set <strong>t</strong>) :(mem_set <strong>t</strong>)
 * predicate mem <strong>t</strong>p (mem_set <strong>t</strong>)
 * function havoc state (mem_set <strong>t</strong>) :state
 * function offset_memset (mem_set <strong>t</strong>) (set int) :(mem_set <strong>t</strong>)

### 'default' Memory Model

This memory model is current the default model for WhyR.

A `state` is a collection of blocks of memory, called `mem_space`s, each separate from one another. It is keyed by `base_id`s, which are integers.

a `pointer 'a` has a `base` and an `offset`. Only pointers from the same base can be non-`separated`.

`load`ing from a pointer calls `load_mem`, which knows what was last stored in it at the specified offset. A `store` will call `store_mem`, which will update the area, returning a new state.

`alloc` lets you allocate new blocks of memory. It returns a pointer to offset 0 of a new block, and also the new state. Base IDs increment after a call to alloc, so two allocated blocks are never returned as the same.

### 'dummy' Memory Model

This memory model only declares the function required above; it defines nothing.

## LLVM Vectors

The theories used for the model for LLVM vectors must have the following public interface, split up into the following theories:

* Vector<strong>T</strong>_<strong>n</strong>
 * type v<strong>t</strong>_<strong>n</strong>
 * constant elem_num : int
 * constant size : int
 * constant elem_size : int
 * function ([]) a<strong>t</strong>_<strong>n</strong> int :<strong>t</strong>
 * function ([=]) a<strong>t</strong>_<strong>n</strong> int <strong>t</strong> :a<strong>t</strong>_<strong>n</strong>

In addition, the theory `VectorT_n` has different interface depending on the vector's element type.
* Integer
 * add, sub, etc. like the version for LLVM floats, but vectors.
 * lsl, lsr, etc. like the version for LLVM floats, but vectors.
* Floating
 * fadd, fsub, etc. like the version for LLVM floats, but vectors.
* Pointer
 * None (yet).

## Functions

All functions must have the following public interface:

* constant entry_state : state
* constant exit_state : state
* constant ret_val : *result*
 * The tpye is the function's return type. Only include if the function returns something.
* predicate execute
* predicate function_requires
* predicate function_ensures