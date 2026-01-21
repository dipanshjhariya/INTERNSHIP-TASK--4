module fir_filter (
    input clk,
    input reset,
    input signed [7:0] x,
    output reg signed [15:0] y
);

    reg signed [7:0] x1, x2, x3;

    always @(posedge clk or posedge reset) begin
        if (reset) begin
            x1 <= 0;
            x2 <= 0;
            x3 <= 0;
            y  <= 0;
        end else begin
            x3 <= x2;
            x2 <= x1;
            x1 <= x;

            y <= (2*x) + (4*x1) + (4*x2) + (2*x3);
        end
    end
endmodule
