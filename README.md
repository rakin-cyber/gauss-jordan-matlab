
clc; clear;

% INPUT AUGMENTED MATRIX 
% Example system:
% 2x + y - z = 8
% -3x - y + 2z = -11
% -2x + y + 2z = -3

A = [2 1 -1 8;
    -3 -1 2 -11;
    -2 1 2 -3];

[n, m] = size(A);

% GAUSS-JORDAN METHOD
for i = 1:n
    
    % Row swapping if pivot is zero
    if A(i,i) == 0
        for k = i+1:n
            if A(k,i) ~= 0
                temp = A(i,:);
                A(i,:) = A(k,:);
                A(k,:) = temp;
                break;
            end
        end
    end
    
    % Make pivot = 1
    A(i,:) = A(i,:) / A(i,i);
    
    % Make other elements in column = 0
    for j = 1:n
        if j ~= i
            A(j,:) = A(j,:) - A(j,i) * A(i,:);
        end
    end
end

% - OUTPUT
disp('Reduced Row Echelon Form:');
disp(A);

disp('Solution:');
disp(A(:,end));
