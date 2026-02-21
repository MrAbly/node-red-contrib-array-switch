# node-red-contrib-array-switch

A custom Node-RED node to dynamically route, filter, and sort arrays of JSON objects.

## Problem Solved

The standard Node-RED `switch` node is great for simple values, but routing an array of objects based on specific properties inside those objects often requires writing custom JavaScript in a `function` node. The `array-switch` node provides a clean, visual UI to solve this problem out of the box.

## How it works

The node receives a JSON array in `msg.payload`. It checks every object in the array against the rules you define. If an object matches a rule, it is grouped into a new array and sent out of the corresponding output port.

### Configuration Guide

When adding rules in the node's properties:

- **Property:** Enter **only** the exact key name from your JSON object.
  - ✅ Correct: `property_key`
  - ❌ Incorrect: `msg.payload.property_key` or `payload.property_key`
- **Operator:** Select the comparison logic (`==`, `!=`, `>`, `<`).
- **Value:** The target value to compare against.

## Features

- **Multiple Rules:** Add as many routing rules as you need. The node generates outputs dynamically.
- **Sorting:** Optional feature to automatically sort the resulting arrays by a specified property key before sending them to the output.
