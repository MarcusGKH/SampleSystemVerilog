# SampleSystemVerilog

## Synchronous FIFO Memory Buffer

This project defines a small but practical SystemVerilog design exercise: a **synchronous FIFO (First-In, First-Out) memory buffer** with a self-checking testbench that can be simulated on **EDA Playground**.

FIFOs are fundamental hardware blocks used to pass data between pipeline stages, packet paths, command queues, and interface logic. Designs like Intel CPU interconnects, PCIe controllers, DMA engines, and streaming data paths rely on FIFO-style buffering to absorb temporary rate differences while preserving transaction order.

The goal of this project is to implement, simulate, and verify a single-clock FIFO that stores data in arrival order and exposes status signals for safe producer and consumer control.

## Project Goals

- Build a parameterized synchronous FIFO in SystemVerilog.
- Support configurable data width and FIFO depth.
- Implement safe write and read behavior using `full` and `empty` status flags.
- Add optional status outputs such as `almost_full`, `almost_empty`, and `count`.
- Create a self-checking SystemVerilog testbench for EDA Playground.
- Verify reset, basic operation, overflow protection, underflow protection, and simultaneous read/write behavior.

## FIFO Requirements

### Clocking And Reset

- The FIFO uses one clock: `clk`.
- All read and write operations occur on the rising edge of `clk`.
- Reset is active-low and synchronous or asynchronous depending on the selected implementation style. The recommended starting point is active-low asynchronous reset named `rst_n`.
- Reset clears the read pointer, write pointer, occupancy count, output data, and status flags.

### Interface

Recommended module interface:

```systemverilog
module sync_fifo #(
	parameter int DATA_WIDTH = 8,
	parameter int DEPTH      = 16
) (
	input  logic                  clk,
	input  logic                  rst_n,

	input  logic                  wr_en,
	input  logic [DATA_WIDTH-1:0] wr_data,
	output logic                  full,
	output logic                  almost_full,

	input  logic                  rd_en,
	output logic [DATA_WIDTH-1:0] rd_data,
	output logic                  empty,
	output logic                  almost_empty,

	output logic [$clog2(DEPTH+1)-1:0] count
);
```

### Functional Behavior

- A write occurs when `wr_en` is high and `full` is low.
- A read occurs when `rd_en` is high and `empty` is low.
- Data must be read in the same order it was written.
- Writes attempted while full must not corrupt stored data.
- Reads attempted while empty must not corrupt pointers or count.
- Simultaneous read and write is allowed when legal:
	- If the FIFO is neither full nor empty, both operations occur and `count` stays unchanged.
	- If the FIFO is empty, the implementation should define whether write-through is supported. The simpler starting implementation does not require same-cycle write-through.
	- If the FIFO is full, a simultaneous read may make space for a write depending on the chosen control logic. The simpler starting implementation may block writes whenever `full` is already asserted.

### Internal Design Plan

The FIFO can be implemented with these internal elements:

- `mem`: unpacked memory array storing `DEPTH` entries of `DATA_WIDTH` bits.
- `wr_ptr`: write pointer, wraps from `DEPTH-1` back to `0`.
- `rd_ptr`: read pointer, wraps from `DEPTH-1` back to `0`.
- `count`: occupancy counter from `0` to `DEPTH`.
- `full`: asserted when `count == DEPTH`.
- `empty`: asserted when `count == 0`.
- `almost_full`: asserted when `count >= DEPTH-1`.
- `almost_empty`: asserted when `count <= 1`.

## Suggested File Structure

When the RTL and testbench are added, use this structure:

```text
SampleSystemVerilog/
	README.md
	rtl/
		sync_fifo.sv
	tb/
		sync_fifo_tb.sv
```

## Testbench Plan

The testbench should be self-checking and suitable for direct simulation on EDA Playground.

### Testbench Components

- Clock generator.
- Reset task.
- FIFO instance using small parameters, for example `DATA_WIDTH = 8` and `DEPTH = 8`.
- Write task that drives `wr_en` and `wr_data` for one clock cycle.
- Read task that drives `rd_en` and compares `rd_data` against expected values.
- SystemVerilog queue used as the reference model.
- Error counter and final pass/fail summary.

### Recommended Test Scenarios

1. **Reset Test**
	 - Apply reset.
	 - Confirm `empty == 1`, `full == 0`, and `count == 0`.

2. **Single Write And Read**
	 - Write one byte.
	 - Read one byte.
	 - Confirm the read value matches the written value.

3. **FIFO Ordering Test**
	 - Write several known values.
	 - Read all values back.
	 - Confirm first-in, first-out ordering.

4. **Full Condition Test**
	 - Write `DEPTH` values.
	 - Confirm `full == 1` and `count == DEPTH`.
	 - Attempt one extra write.
	 - Confirm the extra write is ignored and valid stored data remains intact.

5. **Empty Condition Test**
	 - Read all stored values.
	 - Confirm `empty == 1` and `count == 0`.
	 - Attempt one extra read.
	 - Confirm no pointer or count corruption occurs.

6. **Pointer Wraparound Test**
	 - Fill part of the FIFO.
	 - Read several entries.
	 - Write more entries until pointers wrap.
	 - Read everything back and compare against the reference queue.

7. **Simultaneous Read/Write Test**
	 - Preload the FIFO with data.
	 - Assert `rd_en` and `wr_en` in the same cycle for multiple cycles.
	 - Confirm order is preserved and occupancy behaves as expected.

## EDA Playground Simulation Setup

Use these settings on [EDA Playground](https://www.edaplayground.com/):

- **Language:** SystemVerilog
- **Simulator:** Synopsys VCS, Cadence Xcelium, Siemens Questa, or Aldec Riviera-PRO
- **Top module:** `sync_fifo_tb`
- **Compile option:** enable SystemVerilog support if required by the selected simulator

Place the FIFO RTL in the design pane:

```text
rtl/sync_fifo.sv
```

Place the testbench in the testbench pane:

```text
tb/sync_fifo_tb.sv
```

If using a single EDA Playground design file, paste `sync_fifo.sv` first and `sync_fifo_tb.sv` second, or use separate tabs/files if the selected simulator setup supports them.

## Example Testbench Skeleton

The final testbench can follow this shape:

```systemverilog
module sync_fifo_tb;
	localparam int DATA_WIDTH = 8;
	localparam int DEPTH      = 8;

	logic                  clk;
	logic                  rst_n;
	logic                  wr_en;
	logic [DATA_WIDTH-1:0] wr_data;
	logic                  full;
	logic                  almost_full;
	logic                  rd_en;
	logic [DATA_WIDTH-1:0] rd_data;
	logic                  empty;
	logic                  almost_empty;
	logic [$clog2(DEPTH+1)-1:0] count;

	logic [DATA_WIDTH-1:0] expected_q[$];
	int errors;

	sync_fifo #(
		.DATA_WIDTH(DATA_WIDTH),
		.DEPTH(DEPTH)
	) dut (
		.clk(clk),
		.rst_n(rst_n),
		.wr_en(wr_en),
		.wr_data(wr_data),
		.full(full),
		.almost_full(almost_full),
		.rd_en(rd_en),
		.rd_data(rd_data),
		.empty(empty),
		.almost_empty(almost_empty),
		.count(count)
	);

	initial clk = 1'b0;
	always #5 clk = ~clk;

	task automatic apply_reset();
		rst_n   = 1'b0;
		wr_en   = 1'b0;
		rd_en   = 1'b0;
		wr_data = '0;
		repeat (3) @(posedge clk);
		rst_n = 1'b1;
		@(posedge clk);
	endtask

	task automatic write_fifo(input logic [DATA_WIDTH-1:0] data);
		@(posedge clk);
		if (!full) begin
			expected_q.push_back(data);
		end
		wr_en   <= 1'b1;
		wr_data <= data;
		@(posedge clk);
		wr_en   <= 1'b0;
		wr_data <= '0;
	endtask

	task automatic read_fifo();
		logic [DATA_WIDTH-1:0] expected;

		@(posedge clk);
		if (!empty) begin
			expected = expected_q.pop_front();
		end
		rd_en <= 1'b1;
		@(posedge clk);
		rd_en <= 1'b0;

		if (rd_data !== expected) begin
			$display("ERROR: expected 0x%0h, got 0x%0h", expected, rd_data);
			errors++;
		end
	endtask

	initial begin
		errors = 0;
		apply_reset();

		if (!empty || full || count != 0) begin
			$display("ERROR: reset state is incorrect");
			errors++;
		end

		write_fifo(8'h11);
		write_fifo(8'h22);
		write_fifo(8'h33);
		read_fifo();
		read_fifo();
		read_fifo();

		if (errors == 0) begin
			$display("TEST PASSED");
		end else begin
			$display("TEST FAILED: %0d errors", errors);
		end

		$finish;
	end
endmodule
```

## Implementation Milestones

1. Create `rtl/sync_fifo.sv` with parameters, interface, memory, pointers, and status logic.
2. Add reset behavior and basic write/read operations.
3. Add count tracking and derive `full`, `empty`, `almost_full`, and `almost_empty`.
4. Create `tb/sync_fifo_tb.sv` with clock, reset, tasks, and reference queue.
5. Add directed tests for reset, ordering, full, empty, wraparound, and simultaneous read/write.
6. Run the design on EDA Playground and confirm the final output reports `TEST PASSED`.
7. Expand the testbench with randomized operations after directed tests pass.

## Stretch Goals

- Add assertions for illegal overflow and underflow attempts.
- Add functional coverage for full, empty, almost-full, almost-empty, wraparound, and simultaneous read/write cases.
- Compare a registered-read FIFO against a fall-through FIFO variant.
- Package the FIFO interface using a SystemVerilog `interface` for cleaner testbench wiring.
- Add a constrained-random test that continuously compares DUT behavior against a queue-based scoreboard.

## Expected Outcome

At the end of the project, the repository should contain a reusable synchronous FIFO RTL module and an EDA Playground-compatible testbench. The simulation should clearly report pass/fail status and prove that the FIFO preserves ordering, protects against overflow and underflow, handles pointer wraparound, and behaves correctly during legal simultaneous read/write cycles.