**This section is subject to heavy change as WhyR is refactored and expanded!**

This page details the public interface that WhyR generates in its Why3 output.

## LLVM Integers

## LLVM Floats

## LLVM Arrays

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
 * function alloc state int :(state, <strong>*</strong>p)

## Functions